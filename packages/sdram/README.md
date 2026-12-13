<div align="center">

<h1>sdram</h1>

<a href="https://github.com/OpenXiRang/xrspec"><img alt="spec" src="https://img.shields.io/badge/spec-v0.3-2E3440?style=flat-square"></a>
<img alt="lang" src="https://img.shields.io/badge/lang-BSV+BH-4C6A92?style=flat-square">
<img alt="bus" src="https://img.shields.io/badge/bus-flat-5E81AC?style=flat-square">
<a href="LICENSE-MIT"><img alt="MIT" src="https://img.shields.io/badge/MIT-5E81AC?style=flat-square"></a>
<a href="LICENSE-APACHE"><img alt="Apache-2.0" src="https://img.shields.io/badge/Apache--2.0-6D8CB5?style=flat-square"></a>
<a href="LICENSE-MULAN"><img alt="MulanPSL-2.0" src="https://img.shields.io/badge/MulanPSL--2.0-8FC6D6?style=flat-square"></a>

<sub>Controller for one x16 SDR SDRAM chip with power-up initialisation, distributed auto refresh and single-word access.</sub>

</div>

<hr>

<h3>Configuration</h3>

<div align="center">
<table>
<tr><th align="center" valign="middle"><small>Knob</small></th><th align="center" valign="middle"><small>Default</small></th><th align="center" valign="middle"><small>Type / Domain</small></th><th align="center" valign="middle"><small>Description</small></th></tr>
<tr><td align="center" valign="middle"><small><code>rowBits</code></small></td><td align="center" valign="middle"><small><code>13</code></small></td><td align="center" valign="middle"><small><code>[12, 13]</code></small></td><td align="center" valign="middle"><small>Parameter rowBits</small></td></tr>
<tr><td align="center" valign="middle"><small><code>colBits</code></small></td><td align="center" valign="middle"><small><code>9</code></small></td><td align="center" valign="middle"><small><code>[8, 9]</code></small></td><td align="center" valign="middle"><small>Parameter colBits</small></td></tr>
<tr><td align="center" valign="middle"><small><code>cl</code></small></td><td align="center" valign="middle"><small><code>3</code></small></td><td align="center" valign="middle"><small><code>[2, 3]</code></small></td><td align="center" valign="middle"><small>Parameter cl</small></td></tr>
<tr><td align="center" valign="middle"><small><code>mhz</code></small></td><td align="center" valign="middle"><small><code>100</code></small></td><td align="center" valign="middle"><small><code>[10, 100]</code></small></td><td align="center" valign="middle"><small>Parameter mhz</small></td></tr>
<tr><td align="center" valign="middle"><small><code>openPage</code></small></td><td align="center" valign="middle"><small><code>False</code></small></td><td align="center" valign="middle"><small><code>bool</code></small></td><td align="center" valign="middle"><small>Feature toggle openPage</small></td></tr>
<tr><td align="center" valign="middle"><small><code>burst</code></small></td><td align="center" valign="middle"><small><code>False</code></small></td><td align="center" valign="middle"><small><code>bool</code></small></td><td align="center" valign="middle"><small>Feature toggle burst</small></td></tr>
</table>
</div>

<hr>

<h3>Usage</h3>

```console
$ ran lint sdram
$ ran test sdram
$ ran export sdram -f rdl
```

<hr>

<h3>License</h3>

Licensed under [MIT](LICENSE-MIT), [Apache-2.0](LICENSE-APACHE), or [MulanPSL-2.0](LICENSE-MULAN).
