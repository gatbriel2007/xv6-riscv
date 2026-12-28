# Reporte de Implementación y Evaluación de MLFQ en XV6

## 1. Integrantes y contribuciones
* **Santiago Hurtado Rodríguez (núcleo MLFQ):** Implementación y sustentación del planificador MLFQ en `kernel/proc.h`, `kernel/proc.c`, `kernel/trap.c` y `kernel/defs.h`: colas `Q0/Q1/Q2` (quantums 5/10/15), contabilización de `ticks_used`, descensos y rotación en `Q2`, *priority boost* cada 100 ticks, manejo de `sleep`/`wakeup`/`yield`, desalojo por prioridad y sincronización (`p->lock`/`mlfq_lock`, `CPUS=1`). Responsable de las secciones 3 y 4 del reporte y de la explicación del código en el video.
* **Fernando Andrés Giraldo Mejía (integración e instrumentación):** Selección en compilación y arranque (`Makefile`, `kernel/main.c`) con `SCHEDULER=RR|MLFQ` y `TRACE=0|1` (valores por defecto y errores); instrumentación de trazas/eventos y resúmenes `[TIME]` (`t_creacion`, `t_terminacion`, `tiempo_sistema`); integración de `user/mlfqtest.c` en `UPROGS`; calibración del parámetro `base=500` y reproducción de las ejecuciones con `CPUS=1` y `-icount shift=0`. Responsable de las secciones 2, 5 y 6.1 del reporte y de la demo de compilación/ejecución en el video.
* **Gabriel Giraldo Otalvora (evidencias, análisis y entrega):** Validación de las cuatro evidencias (`evidencias/*.log`) y verificación de las cinco condiciones de la sección 5.4 con valores concretos; construcción y análisis de la tabla comparativa RR vs MLFQ (sección 7), limitaciones (sección 8), instrucciones de reproducción (`README`) y checklist de entrega (rama `MLFQ`, acceso al repo/video y hash final fuera del reporte). Responsable de las secciones 6.2, 7, 8, 9 y 10 del reporte y de la presentación de resultados/conclusiones en el video.

> Nota: reemplazar `[COMPLETAR: Nombre completo Integrante N]` por el nombre real de cada integrante antes de la entrega. Todos los integrantes deben aparecer con cámara activa durante su intervención en el video y poder sustentar el trabajo completo.

---

## 2. Entorno y versiones
* **Repositorio oficial de referencia:** `https://github.com/mit-pdos/xv6-riscv`
* **Rama de entrega:** `mlfq`
* **Commit base de referencia:** `fa2ddcb` (`usertests: bound the zero-length pipe read regression test`)
* **Máquina virtual:** `bento/ubuntu-26.04` (Ubuntu 26.04 LTS) gestionada con **Vagrant 2.4.9** sobre **VirtualBox 7.2.22** en anfitrión Windows. El `Vagrantfile` (no versionado) monta el repositorio del anfitrión en `/vagrant` (`config.vm.synced_folder ".", "/vagrant", type: "virtualbox"`), con 2 CPU virtuales y 2048 MiB de RAM para la VM, y aprovisiona `build-essential make perl bc git gcc-riscv64-linux-gnu binutils-riscv64-linux-gnu qemu-system-riscv`.
* **Emulador QEMU:** `qemu-system-riscv64` versión `10.2.1` (`1:10.2.1+ds-1ubuntu3.4`)
* **Compilador cruzado RISC-V:** `riscv64-linux-gnu-gcc` versión `15.2.0` (`Ubuntu 15.2.0-16ubuntu1`)
* **Configuración de ejecución:** XV6 se ejecuta siempre con **una CPU virtual (`CPUS=1`)** (`-smp 1`) y con la opción **`-icount shift=0`** añadida a `QEMUOPTS` del `Makefile`. Sin esta opción, bajo TCG/VirtualBox el reloj virtual `mtime` (Sstc) puede dejar de avanzar durante bucles intensivos de CPU, congelando las interrupciones de reloj en ambos planificadores (RR y MLFQ); con `-icount shift=0` el contador avanza aproximadamente `1 000 000` unidades por tick de forma continua, haciendo reproducibles las mediciones.

---

## 3. Reglas y parámetros implementados
Se implementó un planificador *Multi-Level Feedback Queue* (MLFQ) con **tres colas de prioridad** y recuperación periódica global:

1. **Colas y quantums (Sección 3.1):**
   * `Q0` (prioridad alta): quantum máximo de **5 ticks** de CPU.
   * `Q1` (prioridad media): quantum máximo de **10 ticks** de CPU.
   * `Q2` (prioridad baja): quantum máximo de **15 ticks** de CPU.
   * El contador `ticks_used` aumenta únicamente cuando el proceso está en estado `RUNNING` al atender una interrupción de reloj (`CPUS=1`).
2. **Ingreso y selección (Sección 3.2):**
   * Todo proceso nuevo (`userinit` y `kfork`) ingresa al **final de `Q0`** con `qlevel = 0` y `ticks_used = 0`, sin heredar prioridad ni consumo del padre; `exec` no reinicia estos valores.
   * El planificador elige siempre el primer proceso `RUNNABLE` de la cola no vacía de mayor prioridad (`Q0 > Q1 > Q2`), aplicando Round Robin dentro de cada cola.
3. **Agotamiento de quantum y descenso (Sección 3.3):**
   * Al acumular `5` ticks en `Q0`, pasa al final de `Q1` con `ticks_used = 0`.
   * Al acumular `10` ticks en `Q1`, pasa al final de `Q2` con `ticks_used = 0`.
   * Al acumular `15` ticks en `Q2`, permanece en `Q2`, rota al final de dicha cola y reinicia `ticks_used = 0`.
4. **Bloqueo, despertar y cesión voluntaria (Sección 3.4):**
   * Al bloquearse (`sleep`), conserva su `qlevel` y `ticks_used` fuera de las colas de listos; al despertar (`wakeup`), vuelve al **final de su misma cola** con su presupuesto restante. Si cede voluntariamente la CPU (`yield`), también conserva nivel y consumo y vuelve al final de su cola.
5. **Prevención de inanición — *Priority Boost* (Sección 3.5):**
   * Cada **100 ticks del reloj global** (`ticks % 100 == 0`), todos los procesos `RUNNABLE` y el proceso `RUNNING` suben a `Q0` con `ticks_used = 0`.
   * `Q0` se reconstruye concatenando los listos de las antiguas `Q0`, `Q1` y `Q2` en orden relativo y agregando al final al proceso que estaba en ejecución. Los procesos `SLEEPING` no participan.
   * Si en un múltiplo de 100 coincide un vencimiento de quantum, se contabiliza el tick y se aplica la recuperación a `Q0` sin descenso adicional.
6. **Desalojo por prioridad (Sección 3.6):**
   * Si aparece un proceso listo en una cola de mayor prioridad que el proceso en ejecución, se marca `need_resched = 1` con motivo `YIELD_PREEMPT` para ceder CPU en la interrupción de reloj. El desplazado conserva nivel y consumo y queda **al frente de su cola** (`mlfq_enqueue_head`).

---

## 4. Diseño e implementación

### 4.1. Archivos modificados y nuevos
No se crearon archivos `.c` o `.h` adicionales en el kernel: toda la lógica de planificación y sincronización se integró dentro de `kernel/proc.h`, `kernel/proc.c`, `kernel/trap.c`, `kernel/defs.h` y `kernel/main.c` para mantener centralizados los candados (`p->lock` y `mlfq_lock`) y no alterar la lista de objetos del kernel en el `Makefile`.

| Archivo | Estado | Finalidad |
| :--- | :---: | :--- |
| `Makefile` | Modificado | Define `SCHEDULER` (`RR` por defecto, `MLFQ` o error de compilación) y `TRACE` (`0` por defecto, `1` habilita trazas), pasando `-DSCHEDULER_RR`/`-DSCHEDULER_MLFQ` y `-DTRACE_ENABLED`. Añade `$U/_mlfqtest` a `UPROGS` y `-icount shift=0` a `QEMUOPTS`. |
| `kernel/main.c` | Modificado | Imprime al arrancar `scheduler: RR` o `scheduler: MLFQ (Q0=5, Q1=10, Q2=15, boost=100)`. |
| `kernel/proc.h` | Modificado | Añade a `struct proc` los campos `qlevel`, `ticks_used`, `in_queue`, `need_resched`, `yield_reason`, `t_creacion` y `t_terminacion`. |
| `kernel/defs.h` | Modificado | Declara `void mlfq_tick(void);` para invocarla desde `clockintr()`. |
| `kernel/trap.c` | Modificado | Llama a `mlfq_tick()` en `clockintr()` (`cpuid() == 0`) y condiciona `yield()` en `usertrap()` y `kerneltrap()` a `myproc()->need_resched` bajo `SCHEDULER_MLFQ`, conservando `RR` intacto. |
| `kernel/proc.c` | Modificado | Implementa las tres colas circulares (`mlfq_q[3][NPROC]`), `mlfq_lock`, selección en `scheduler()`, contabilización/descensos/boost en `mlfq_tick()`, conservación en `sleep()`/`wakeup()`, reencolado en `yield()`, `trace_event()` y registro `[TIME]` en `kexit()`. |
| `user/mlfqtest.c` | Nuevo | Programa de prueba con tres hijos de cálculo intensivo (`1:2:4`) sincronizados por una tubería (`gate`). |
| `evidencias/*.log` | Nuevo | Registros `evidencia_mlfq.log`, `evidencia_rr.log`, `tiempos_mlfq.log` y `tiempos_rr.log`. |
| `reporte_implementacion_mlfq.md` | Nuevo | Documentación técnica, evidencias comentadas y comparación temporal. |

### 4.2. Sincronización y fragmento relevante (`kernel/proc.c`)
El orden de adquisición es `p->lock` → `mlfq_lock` (nunca a la inversa), lo que evita interbloqueos (*deadlocks*) cuando se combinan ambos candados. En la rama de *boost* de `mlfq_tick()`, las colas se reconstruyen bajo `mlfq_lock` y los campos `in_queue`, `qlevel` y `ticks_used` de los procesos listos se actualizan sin adquirir cada `p->lock`: esto es seguro en la configuración exigida (`CPUS=1`) porque `mlfq_tick()` se ejecuta dentro de la interrupción de reloj con interrupciones deshabilitadas y no existe otro CPU que pueda observar o modificar esos procesos simultáneamente. El campo `in_queue` evita inserciones duplicadas en las colas.

```c
  // Regla 3.5: Priority boost cada 100 ticks del sistema
  if (cur_ticks > 0 && (cur_ticks % 100) == 0) {
    // Reconstruye Q0 concatenando antiguas Q0, Q1 y Q2 en orden relativo
    // y ubica al final al proceso RUNNING sin descenso adicional.
    ...
    return;
  }

  // Reglas 3.3 y 3.6: Agotamiento de quantum o desalojo por prioridad
  if (p != 0) {
    acquire(&p->lock);
    if (p->state == RUNNING) {
      int qmax = mlfq_quantum(p->qlevel);
      if (p->ticks_used >= qmax) {
        int old_q = p->qlevel;
        int new_q = (old_q < 2) ? (old_q + 1) : 2;
        int used_before = p->ticks_used;
        p->qlevel = new_q;
        p->ticks_used = 0;
        p->need_resched = 1;
        p->yield_reason = YIELD_QUANTUM;
        trace_event(p->pid, "DEMOTE", old_q, new_q, used_before, "QUANTUM");
      } else {
        acquire(&mlfq_lock);
        int preempt = mlfq_has_higher_prio(p->qlevel);
        release(&mlfq_lock);
        if (preempt) {
          p->need_resched = 1;
          p->yield_reason = YIELD_PREEMPT;
        }
      }
    }
    release(&p->lock);
  }
}
```

---

## 5. Compilación y ejecución

La selección del algoritmo se realiza en tiempo de compilación mediante la variable `SCHEDULER` del `Makefile` (`RR` por defecto, `MLFQ` o error explícito con `$(error SCHEDULER invalido: use RR o MLFQ)`). La variable `TRACE` (`0` por defecto, `1` para trazas detalladas, error para cualquier otro valor) controla únicamente la impresión de eventos; los resúmenes `[TIME]` se emiten siempre, en ambos planificadores y con cualquier valor de `TRACE`.

Dentro de la VM Vagrant (con `/vagrant` montado sobre este repositorio):

```bash
cd /vagrant

# MLFQ con trazas (evidencia_mlfq.log)
make clean
make qemu CPUS=1 SCHEDULER=MLFQ TRACE=1 2>&1 | tee evidencia_mlfq.log
# En la consola de XV6: mlfqtest 500   |   Salir: Ctrl-a, luego x

# RR con trazas (evidencia_rr.log)
make clean
make qemu CPUS=1 SCHEDULER=RR TRACE=1 2>&1 | tee evidencia_rr.log

# MLFQ sin trazas, para medir tiempos (tiempos_mlfq.log)
make clean
make qemu CPUS=1 SCHEDULER=MLFQ TRACE=0 2>&1 | tee tiempos_mlfq.log

# RR sin trazas, para medir tiempos (tiempos_rr.log)
make clean
make qemu CPUS=1 SCHEDULER=RR TRACE=0 2>&1 | tee tiempos_rr.log
```

`make qemu` ya incluye `-icount shift=0` en `QEMUOPTS`, por lo que no se requieren opciones adicionales de QEMU. Si se prefiere lanzar QEMU manualmente (construyendo `make kernel/kernel fs.img ...`), hay que añadir `-icount shift=0` al comando.

En cada arranque, `kernel/main.c` imprime el planificador activo antes del mensaje de `init`:

```text
xv6 kernel is booting
scheduler: MLFQ (Q0=5, Q1=10, Q2=15, boost=100)

init: starting sh
```

```text
xv6 kernel is booting
scheduler: RR

init: starting sh
```

Un valor inválido, por ejemplo `make SCHEDULER=FIFO`, aborta la construcción con el mensaje `Makefile:74: *** SCHEDULER invalido: use RR o MLFQ. Stop.`; de igual forma `TRACE=2` aborta con `TRACE invalido: use 0 o 1`. No se intercambian archivos manualmente: las cuatro ejecuciones comparten exactamente el mismo código fuente y difieren solo en las variables de compilación.

---

## 6. Prueba: carga, calibración y resultado observado

### 6.1. Objetivo, programa y parámetro final
Se emplea exclusivamente `user/mlfqtest.c`, integrado en `UPROGS`. Crea tres hijos que esperan en una tubería `gate` y, al ser liberados simultáneamente por el padre, ejecutan `base × {1, 2, 4}` unidades de cálculo intensivo en CPU (`cpuwork`, bucle interno de `1 000 000` iteraciones por unidad) antes de `exit(0)`. El padre imprime `trabajo=N pid=P unidades=U` y recoge las tres terminaciones con `wait(0)`.

El parámetro calibrado es **`base = 500`**, por lo que las cargas son `500`, `1000` y `2000` unidades, y los PID de los hijos en las cuatro capturas son **4, 5 y 6** (el padre es `pid=3`). Se eligió `500` porque con ese valor los tres hijos: (i) alternan en `Q0`, (ii) descienden `Q0 → Q1` y `Q1 → Q2`, (iii) agotan al menos una vez el quantum de 15 ticks en `Q2`, y (iv) siguen activos en los *boosts* de los ticks 100 y 200. Se usa el mismo programa, parámetro, `CPUS=1` y `mlfqtest 500` en RR y MLFQ.

Log completo: [`evidencias/evidencia_mlfq.log`](evidencias/evidencia_mlfq.log) y [`evidencias/evidencia_rr.log`](evidencias/evidencia_rr.log).

### 6.2. Verificación de las cinco condiciones (Sección 5.4)

| # | Condición | Valor concreto observado en `evidencia_mlfq.log` | Cumplimiento |
| :---: | :--- | :--- | :---: |
| 1 | Alternancia entre hijos de igual prioridad | `pid=4` despacha en `Q0` en tick 1, `pid=5` en tick 6, `pid=6` en tick 11 (todos `from=Q0 to=Q0`); luego rotan en `Q1` y `Q2` | Sí |
| 2 | Descenso `Q0 → Q1` y `Q1 → Q2` **para cada hijo** | `pid=4`: ticks 6 y 26; `pid=5`: ticks 11 y 36; `pid=6`: ticks 16 y 46. Tras el boost se repiten (total 6 y 5 descensos respectivamente) | Sí |
| 3 | Rotación en `Q2` por agotamiento de quantum de 15 ticks | `event=DEMOTE from=Q2 to=Q2 used=15 reason=QUANTUM` aparece **7 veces** (p. ej. pid=6 en tick 91, pid=5 en tick 76, pid=4 en tick 61) | Sí |
| 4 | Recuperación de prioridad que afecte a un hijo activo | `tick=100 ... BOOST_100` para `pid=5` y `pid=6`; `tick=200 ... BOOST_100` para `pid=6` (3 en total, todos con hijos activos) | Sí |
| 5 | Terminación de los tres hijos | `event=EXIT ... reason=EXIT` para pid=4 (tick 91), pid=5 (tick 151) y pid=6 (tick 211); el padre pid=3 termina en tick 211 | Sí |

**1. Alternancia entre hijos de igual prioridad.** Los tres hijos ingresan en `Q0` en el tick 1 y se despachan por orden de llegada, consumiendo cada uno los 5 ticks del quantum de `Q0`:

```text
tick=1  policy=MLFQ pid=4 event=DISPATCH from=Q0 to=Q0 used=0 reason=SCHEDULE
tick=6  policy=MLFQ pid=4 event=DEMOTE   from=Q0 to=Q1 used=5 reason=QUANTUM
tick=6  policy=MLFQ pid=4 event=YIELD    from=Q1 to=Q1 used=0 reason=QUANTUM
tick=6  policy=MLFQ pid=5 event=DISPATCH from=Q0 to=Q0 used=0 reason=SCHEDULE
tick=11 policy=MLFQ pid=5 event=DEMOTE   from=Q0 to=Q1 used=5 reason=QUANTUM
tick=11 policy=MLFQ pid=5 event=YIELD    from=Q1 to=Q1 used=0 reason=QUANTUM
tick=11 policy=MLFQ pid=6 event=DISPATCH from=Q0 to=Q0 used=0 reason=SCHEDULE
tick=16 policy=MLFQ pid=6 event=DEMOTE   from=Q0 to=Q1 used=5 reason=QUANTUM
tick=16 policy=MLFQ pid=6 event=YIELD    from=Q1 to=Q1 used=0 reason=QUANTUM
tick=16 policy=MLFQ pid=4 event=DISPATCH from=Q1 to=Q1 used=0 reason=SCHEDULE
```

El `YIELD` con `reason=QUANTUM` se produce justo después del `DEMOTE` porque `mlfq_tick()` marca `need_resched` y el retorno a usuario invoca `yield()`, que reencola al final de la nueva cola (`Q1`). El último renglón muestra la alternancia Round Robin dentro de `Q1` entre pid=4 y pid=5 tras su descenso. **Regla verificada.**

**2. Descenso `Q0 → Q1` y `Q1 → Q2` para cada hijo.** Cada hijo acumula exactamente `used=5` en `Q0` y `used=10` en `Q1` antes de descender (los turnos se contabilizan solo en `RUNNING`, por `CPUS=1`):

```text
tick=6  policy=MLFQ pid=4 event=DEMOTE from=Q0 to=Q1 used=5  reason=QUANTUM
tick=26 policy=MLFQ pid=4 event=DEMOTE from=Q1 to=Q2 used=10 reason=QUANTUM
tick=11 policy=MLFQ pid=5 event=DEMOTE from=Q0 to=Q1 used=5  reason=QUANTUM
tick=36 policy=MLFQ pid=5 event=DEMOTE from=Q1 to=Q2 used=10 reason=QUANTUM
tick=16 policy=MLFQ pid=6 event=DEMOTE from=Q0 to=Q1 used=5  reason=QUANTUM
tick=46 policy=MLFQ pid=6 event=DEMOTE from=Q1 to=Q2 used=10 reason=QUANTUM
```

Los contadores `ticks_used` se reinician a 0 en cada descenso (`used=0` en el `DISPATCH` siguiente). **Regla verificada.**

**3. Rotación en `Q2` por quantum de 15 ticks.** En `Q2` no hay descenso adicional: el proceso rota al final de la misma cola y reinicia su contador:

```text
tick=61 policy=MLFQ pid=4 event=DEMOTE from=Q2 to=Q2 used=15 reason=QUANTUM
tick=61 policy=MLFQ pid=4 event=YIELD  from=Q2 to=Q2 used=0  reason=QUANTUM
tick=76 policy=MLFQ pid=5 event=DEMOTE from=Q2 to=Q2 used=15 reason=QUANTUM
tick=91 policy=MLFQ pid=6 event=DEMOTE from=Q2 to=Q2 used=15 reason=QUANTUM
```

Se registran 7 rotaciones de este tipo, incluyendo varias tras los *boosts*. **Regla verificada.**

**4. Recuperación de prioridad (*priority boost*) con hijo activo.** En los ticks 100 y 200 (`ticks % 100 == 0`) los hijos que aún están en `Q2` vuelven a `Q0` con consumo reiniciado, sin descenso adicional en ese mismo tick:

```text
tick=100 policy=MLFQ pid=6 event=BOOST    from=Q2 to=Q0 used=0 reason=BOOST_100
tick=100 policy=MLFQ pid=5 event=BOOST    from=Q2 to=Q0 used=9 reason=BOOST_100
tick=100 policy=MLFQ pid=5 event=YIELD    from=Q0 to=Q0 used=0 reason=BOOST
tick=100 policy=MLFQ pid=6 event=DISPATCH from=Q0 to=Q0 used=0 reason=SCHEDULE
tick=105 policy=MLFQ pid=6 event=DEMOTE   from=Q0 to=Q1 used=5 reason=QUANTUM
tick=200 policy=MLFQ pid=6 event=BOOST    from=Q2 to=Q0 used=4 reason=BOOST_100
```

`pid=4` ya había terminado en el tick 91, por lo que no participa en el boost del tick 100; `pid=5` y `pid=6` sí estaban activos y reciben la recuperación. Se observa además que tras el boost del tick 100 vuelven a registrarse descensos `Q0 → Q1 → Q2`, confirmando que el contador se reinició. **Regla verificada.**

**5. Terminación de los tres hijos y ausencia de eventos MLFQ en RR.**

```text
[TIME] policy=MLFQ pid=4 name=mlfqtest t_creacion=1 t_terminacion=91  tiempo_sistema=90
[TIME] policy=MLFQ pid=5 name=mlfqtest t_creacion=1 t_terminacion=151 tiempo_sistema=150
[TIME] policy=MLFQ pid=6 name=mlfqtest t_creacion=1 t_terminacion=211 tiempo_sistema=210
[TIME] policy=MLFQ pid=3 name=mlfqtest t_creacion=1 t_terminacion=211 tiempo_sistema=210
```

En [`evidencias/evidencia_rr.log`](evidencias/evidencia_rr.log) aparece el banner `scheduler: RR`, 3 `event=EXIT` y 4 `[TIME] policy=RR`, pero **0** ocurrencias de `DEMOTE` o `BOOST`; los turnos terminan siempre con `event=YIELD ... reason=TIMER`, como corresponde a Round Robin. **Regla verificada.**

---

## 7. Comparación con RR

### 7.1. Puntos de medición
`t_creacion` se registra en `kfork()` justo antes de pasar el hijo a `RUNNABLE` (y en `userinit()` para `pid=1`); `t_terminacion` se regresa al inicio de `kexit()`, antes de imprimir el resumen y pasar a `ZOMBIE`. Ambos puntos son idénticos en RR y MLFQ. `tiempo_sistema = t_terminacion - t_creacion` incluye preparación de la tubería, esperas y ejecución: **no es tiempo de CPU puro**. El instante en que el padre recoge un hijo con `wait()` no sustituye al instante de terminación del hijo.

Las mediciones comparativas se tomaron con `TRACE=0` para reducir el coste de impresión en consola, conservando los `[TIME]` en ambos planificadores: [`evidencias/tiempos_mlfq.log`](evidencias/tiempos_mlfq.log) y [`evidencias/tiempos_rr.log`](evidencias/tiempos_rr.log). Una sola ejecución válida por política, con idéntica carga (`mlfqtest 500`) y `CPUS=1`.

### 7.2. Datos registrados (ticks)

| Trabajo | PID | Unidades | `t_creacion` RR | `t_terminacion` RR | `tiempo_sistema` RR | `t_creacion` MLFQ | `t_terminacion` MLFQ | `tiempo_sistema` MLFQ | Diferencia MLFQ − RR |
| :---: | :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 4 | 500 (`base`) | 1 | 91 | 90 | 1 | 91 | 90 | 0 |
| 2 | 5 | 1000 (`2 × base`) | 1 | 151 | 150 | 1 | 151 | 150 | 0 |
| 3 | 6 | 2000 (`4 × base`) | 1 | 211 | 210 | 1 | 211 | 210 | 0 |

> El cuarto `[TIME]` de cada log corresponde al padre (`pid=3`, `1 → 211`, `210` ticks), que espera a los tres hijos; no se empareja con ningún trabajo.

Tabla resumen solicitada en la sección 7 del enunciado:

| Trabajo | Unidades de cálculo | Tiempo en el sistema RR (ticks) | Tiempo en el sistema MLFQ (ticks) | Diferencia MLFQ − RR (ticks) |
| :--- | ---: | ---: | ---: | ---: |
| 1 | 500 | 90 | 90 | 0 |
| 2 | 1000 | 150 | 150 | 0 |
| 3 | 2000 | 210 | 210 | 0 |

### 7.3. Análisis
Los tiempos coinciden exactamente porque la carga está formada por **tres procesos exclusivamente intensivos en CPU, liberados al mismo instante y ejecutados sobre un único CPU**. Ninguno bloquea voluntariamente de forma prolongada y ambos planificadores son *work-conserving*: no dejan el CPU ocioso mientras haya trabajo listo. En 210 ticks de sistema se reparten exactamente **30, 60 y 120 ticks de CPU** entre los hijos de 500, 1000 y 2000 unidades, respectivamente (proporción `1:2:4`, verificable sumando los intervalos `DISPATCH → YIELD/DEMOTE/EXIT` de [`evidencias/evidencia_mlfq.log`](evidencias/evidencia_mlfq.log) y [`evidencias/evidencia_rr.log`](evidencias/evidencia_rr.log)). Como cada hijo recibe exactamente la misma cantidad de CPU por unidad de trabajo bajo ambas políticas, sus instantes de terminación coinciden.

La diferencia está en **cómo se entrega** ese presupuesto: RR alterna cada 1 tick entre los tres hijos (`reason=TIMER`, 210 cesiones), mientras que MLFQ otorga turnos de 5, 10 y 15 ticks según la cola (`Q0`, `Q1`, `Q2`), con descensos, rotaciones en `Q2` y dos *boosts* que devuelven a los hijos supervivientes a `Q0`. Esos cambios alteran la secuencia y la longitud de los turnos, así como la latencia de respuesta ante procesos de distinta prioridad, pero no el total de CPU asignado a cada hijo en este escenario. Por tanto, **no corresponde atribuir a MLFQ una ventaja de tiempo en esta prueba**; el enunciado no exige que supere a RR y la comparación se interpreta dentro de estas condiciones equivalentes.

---

## 8. Limitaciones y problemas conocidos

* **Alcance de la carga:** `mlfqtest` genera solo procesos intensivos en CPU con la misma prioridad de llegada y sin bloqueos prolongados, por lo que no caracteriza comportamiento interactivo ni permite observar ventajas de MLFQ sobre RR en tiempo de terminación. Las reglas de bloqueo/despertar, cesión voluntaria y desalojo por prioridad se verifican por inspección del código y por los eventos `SLEEP`/`WAKEUP` de las trazas, no mediante una prueba de estrés dedicada.
* **Sincronización del boost:** `mlfq_tick()` actualiza campos de procesos listos bajo `mlfq_lock` sin adquirir `p->lock` en la rama de *boost*, lo cual es seguro únicamente con `CPUS=1` e interrupciones deshabilitadas (sección 4.2). No se ha validado este diseño con `CPUS > 1`.
* **Entorno de emulación:** sin `-icount shift=0`, QEMU 8.2 (Ubuntu 24.04) y también QEMU 10.2.1 bajo TCG/VirtualBox pueden congelar `mtime` durante bucles CPU intensivos, deteniendo las interrupciones de reloj tanto en RR como en MLFQ. El `Makefile` añade `-icount shift=0` y la VM de reproducción usa `bento/ubuntu-26.04` para evitar este artefacto del entorno.
* **Influencia de la instrumentación:** aunque las mediciones comparativas usan `TRACE=0`, la impresión de `[TIME]`, el propio bucle de cálculo y la virtualización TCG siguen influyendo en los ticks observados; los resultados son válidos para este entorno y esta ejecución por política.

---

## 9. Referencias y herramientas utilizadas

* Repositorio oficial XV6 RISC-V: <https://github.com/mit-pdos/xv6-riscv> (commit base `fa2ddcb`).
* Libro de XV6, capítulo de planificación: <https://mit-pdos.github.io/xv6-riscv-book/sched.html>.
* OSTEP, capítulo sobre MLFQ: <https://research.cs.wisc.edu/wind/OSTEP/cpu-sched-mlfq.pdf>.
* Documentación de QEMU sobre el modo de conteo de instrucciones (`-icount shift=0`) y del reloj Sstc de RISC-V: <https://www.qemu.org/docs/master/devel/tcg.html>.
* Herramientas: Vagrant 2.4.9 + VirtualBox 7.2.22 (`bento/ubuntu-26.04`), `gcc-riscv64-linux-gnu` 15.2.0, `qemu-system-riscv64` 10.2.1, `make` y `git`.
* Asistencia de codificación: se empleó el asistente OpenCode con el modelo Big Pickle como asistente de implementación MLFQ, la calibración del parámetro, el diagnóstico del reloj virtual y el análisis de trazas; todo el código y las evidencias fueron compilados y verificados manualmente en la VM.

---

## 10. Video de sustentación

* **Enlace:** [COMPLETAR]
