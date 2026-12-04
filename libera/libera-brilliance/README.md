# libera-brilliance

Template for **Libera Brilliance** units running the standard Instrumentation
Technologies EPICS driver **2.00** (`liberaSupport`, C rewrite, CSPI/driver 2.00,
see [`RELEASE_NOTES`](RELEASE_NOTES)), installed on the unit in `/opt/epics-libera`.
Not to be confused with [`../libera-sppp`](../libera-sppp) (Brilliance with the
single-pass SPPP firmware: `ENV_K*`/`ENV_SUM_OFFSET`, SA counter/status) or
[`../libera-bplus`](../libera-bplus) (Brilliance+).

`db/*.template` and `dbd/` are the vendor files unchanged. `db/bpm_common.db` adds the
common BPM interface (see [`../README.md`](../README.md)) with the same short names as
`libera-sppp`: `<iocprefix>:{X,Y,SUM,A,B,C,D,Q}`, `:{A,B,C,D}_RAW`, `:{X,Y,SUM}_BUF`.

Ports (`liberaInit`) and record prefixes `<iocprefix>:<PORT>:`:

| port | default | ioc key |
|---|---|---|
| ENV, FA (8192), ADC (1024), SA | always | |
| ADCSP, ADCCW (1024) | on | `adcsp`, `adccw` |
| PM (16000) | on | `pm` |
| AVGSUM | on | `avgsum` |
| DD1 (1000, dec 64), DD2 (10000 raw I/Q), DD3 (30000), DD4 (400000, ignore trigger) | on | `dd` |

`dd` replaces the Data on Demand list, e.g. to drop the large DD4 buffer:

```yaml
dd:
  - { name: DD1, nelm: 1000, dec: 64 }
  - { name: DD2, nelm: 10000, raw: 1 }   # raw: IA,QA,..,QD waveforms
```

Other keys: `iocbin` (default `/opt/epics-libera/bin/linux-arm/libera`), `buf_nelm`
(X/Y/SUM_BUF size, default 1000), `ntp_servers`, `iocinit` (`dbpf <iocprefix>:<name>`
after iocInit, e.g. `name: ENV:ENV_SWITCHES_SP`).

Example:

```yaml
libera02:
  name: libera02
  template: libera-brilliance
  iocprefix: ACC:DIA:LIB02:BPSA3001
  host: libera02.lnf.infn.it
  exec: start.sh
```
