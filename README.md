<div align="center">

<h1>ipmem</h1>

<a href="https://github.com/OpenXiRang/xrspec"><img alt="spec" src="https://img.shields.io/badge/spec-v2.0.0-4C6A92?style=flat-square"></a>
<img alt="layer" src="https://img.shields.io/badge/layer-L4-2E3440?style=flat-square">
<a href="LICENSE-MIT"><img alt="MIT" src="https://img.shields.io/badge/MIT-5E81AC?style=flat-square"></a>
<a href="LICENSE-APACHE"><img alt="Apache-2.0" src="https://img.shields.io/badge/Apache--2.0-6D8CB5?style=flat-square"></a>
<a href="LICENSE-MULAN"><img alt="MulanPSL-2.0" src="https://img.shields.io/badge/MulanPSL--2.0-8FC6D6?style=flat-square"></a>

<sub>Store · Buffer · Protect — SRAM, ROM, DDR, flash, QSPI, and eFuse controllers. (9 packages).</sub>

</div>

<hr>

<h3>Packages</h3>

<div align="center">
<table>
<tr><th align="center" valign="middle"><small><small>Package</small></small></th><th align="center" valign="middle"><small><small>Maturity</small></small></th><th align="center" valign="middle"><small><small>Summary</small></small></th></tr>
<tr><td align="center" valign="middle"><small><small><code>ddrc</code></small></small></td><td align="center" valign="middle"><small><small><code>simulated</code></small></small></td><td align="center" valign="middle"><small><small>DFI DDR memory controller with programmable JEDEC timing, periodic auto-refresh, byte-masked writes and optional Hsiao SECDED ECC.</small></small></td></tr>
<tr><td align="center" valign="middle"><small><small><code>efuse</code></small></small></td><td align="center" valign="middle"><small><small><code>simulated</code></small></small></td><td align="center" valign="middle"><small><small>One-time programmable eFuse array enforcing monotone OR-only burning, irreversible per-word locks, and optional ECC.</small></small></td></tr>
<tr><td align="center" valign="middle"><small><small><code>hyperbus</code></small></small></td><td align="center" valign="middle"><small><small><code>simulated</code></small></small></td><td align="center" valign="middle"><small><small>HyperRAM/HyperFlash memory controller with CA[47:0] command framing, RWDS latency/masking, and tCSM watchdog.</small></small></td></tr>
<tr><td align="center" valign="middle"><small><small><code>nand</code></small></small></td><td align="center" valign="middle"><small><small><code>simulated</code></small></small></td><td align="center" valign="middle"><small><small>ONFI 8-bit asynchronous NAND flash controller with timed CLE/ALE/WE/RE waveforms, R/B# edge IRQ, write-protect gating and optional Hsiao SECDED ECC.</small></small></td></tr>
<tr><td align="center" valign="middle"><small><small><code>pflash</code></small></small></td><td align="center" valign="middle"><small><small><code>simulated</code></small></small></td><td align="center" valign="middle"><small><small>QEMU cfi.pflash01 compatible NOR flash controller with CFI query, program, erase, and lock.</small></small></td></tr>
<tr><td align="center" valign="middle"><small><small><code>qmem</code></small></small></td><td align="center" valign="middle"><small><small><code>simulated</code></small></small></td><td align="center" valign="middle"><small><small>Execute in place from an SPI flash and keep data in an SPI PSRAM: two chips on one SCK and IO, one window on the bus.</small></small></td></tr>
<tr><td align="center" valign="middle"><small><small><code>rom</code></small></small></td><td align="center" valign="middle"><small><small><code>simulated</code></small></small></td><td align="center" valign="middle"><small><small>Read-only memory with a build-time image, supporting 1-cycle macro timing or 0-wait LUT lookup.</small></small></td></tr>
<tr><td align="center" valign="middle"><small><small><code>sdram</code></small></small></td><td align="center" valign="middle"><small><small><code>simulated</code></small></small></td><td align="center" valign="middle"><small><small>Controller for one x16 SDR SDRAM chip with power-up initialisation, distributed auto refresh and single-word access.</small></small></td></tr>
<tr><td align="center" valign="middle"><small><small><code>sram</code></small></small></td><td align="center" valign="middle"><small><small><code>formal</code></small></small></td><td align="center" valign="middle"><small><small>Parameterized on-chip SRAM with optional synchronous macro timing and Hsiao (39,32) SECDED ECC.</small></small></td></tr>
</table>
</div>

<h3>Verify</h3>

```console
$ xirang lint <package>
$ xirang test <package>
```

<hr>

<h3>License</h3>

Licensed under [MIT](LICENSE-MIT), [Apache-2.0](LICENSE-APACHE), or [MulanPSL-2.0](LICENSE-MULAN).
