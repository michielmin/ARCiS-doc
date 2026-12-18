# Instrument simulation

ARCiS can produce simulated observations including a rough estimate of the noise as a
function of wavelength.

!!! warning "Use at your own risk"
    This is **not** a replacement for a proper instrument simulation. It only includes
    photon noise and is meant to get a very rough estimate of the expected performance.

Instruments are numbered:

```ini
instrument1:name='NIRSPEC'
instrument1:ntrans=2
instrument2:name='MIRI'
instrument2:ntrans=1
```

| Sub-keyword | Meaning |
|---|---|
| `name` | `ARIEL`, `JWST`, `MIRI`, `NIRSPEC`, `WFC3`, `HWO` (direct imaging, see [below](#noise-model-for-direct-imaging-with-hwo)), `HWOTRANS` (HWO transits), or the name of a file with an instrument simulation in ExoSim format |
| `ntrans` | Number of transits to average. With `ntrans=0` the number of transits is chosen such that at each wavelength 7 scale heights are observed at 5σ |
| `tint` | Integration time [hours] |

For each instrument the files `obs_trans_<name>`, `obs_emis_<name>` and
`obs_emisR_<name>` are written, with columns wavelength [µm], value, error and spectral
resolution R. `obs_trans_noise_<name>` and `obs_emisR_noise_<name>` contain the same
spectra with random noise added. The header lists the transit time, number of transits
and integration time. The format matches the [observation file
format](retrieval.md#observation-files), so the output can be used directly as input for
a test retrieval.

For HWO, the exozodi level (in zodis) is set with `exozodi` (default 3).

## Noise model for direct imaging with HWO

For `HWO` the noise on the planet-to-star contrast of the reflected light / emission
spectrum (`obs_emisR_HWO`) is a pure photon noise estimate, inspired by
[Damiano et al. (2025)](https://ui.adsabs.harvard.edu/abs/2025AJ....169...97D). All
contributions are expressed relative to the stellar flux density \(F_{\star,\nu}\) as observed
without a coronagraph. The uncertainty on the contrast \(F_p/F_\star\) per spectral
resolution element is

\[
\sigma = \sqrt{\frac{F_p/F_\star + f_\mathrm{HCI} + f_\mathrm{zodi} + f_\mathrm{th}}{f_\mathrm{inst}\,N_{\mathrm{phot},\star}}},
\]

with a noise floor of \(10^{-13}\). The terms are explained below.

### Stellar photons

\(N_{\mathrm{phot},\star}\) is the number of stellar photons collected without a coronagraph
in one resolution element:

\[
N_{\mathrm{phot},\star} = \frac{F_{\star,\nu}}{h}\,\frac{\pi D^2}{4}\,\frac{t_\mathrm{int}}{\mathcal{R}},
\]

with \(D = 7\,\)m the mirror diameter, \(t_\mathrm{int}\) the integration time and
\(\mathcal{R} = \lambda/\Delta\lambda\) the spectral resolution (\(\mathcal{R}=7\) below
\(0.45\,\mu\)m, \(140\) up to \(1\,\mu\)m and \(70\) up to \(1.85\,\mu\)m). In the code the factor
\(1/h\) appears as \(1.51\cdot10^{7}\) photons s\(^{-1}\) m\(^{-2}\) Jy\(^{-1}\) per unit \(\ln\lambda\).

### Instrument and coronagraph

- \(f_\mathrm{inst} = 0.2\): total throughput of the instrument.
- \(f_\mathrm{HCI} = 10^{-10}\): residual starlight at the location of the planet after the coronagraph.

### Exozodiacal dust

According to [Hu et al. (2021)](https://ui.adsabs.harvard.edu/abs/2021JATIS...7b1205H),
dust at three times the solar system level has half the brightness of an Earth-like planet
at \(0.7\,\mu\)m, for \(d = 6\,\)pc and \(D = 7\,\)m. The dust signal scales with the PSF size
squared. Its surface brightness does not depend on distance, while the stellar flux scales
as \(d^{-2}\), so relative to the star it scales as \(d^2\):

\[
f_\mathrm{zodi} = 0.5\cdot10^{-10}\left(\frac{N_\mathrm{zodi}}{3}\right)\left(\frac{\lambda}{0.7\,\mu\mathrm{m}}\right)^2\left(\frac{7\,\mathrm{m}}{D}\right)^2\left(\frac{d}{6\,\mathrm{pc}}\right)^2,
\]

where \(N_\mathrm{zodi}\) is set with `exozodi`.

### Thermal emission of the telescope

*(Added December 2026.)* The telescope optics are modelled as a blackbody at
\(T_\mathrm{tel} = 290\,\)K with an effective emissivity \(\epsilon = 0.1\), which accounts for
the cumulative emission of the many reflective surfaces in the telescope and coronagraph.

The thermal photons are received in a single spatial mode. For a diffraction limited
telescope observing a point source the étendue of one mode is \(A\,\Omega = \lambda^2\), with
\(A = \pi D^2/4\) the collecting area. The solid angle on the sky is therefore
\(\Omega = 4\lambda^2/(\pi D^2)\). Thermal and stellar photons are collected over the same
area \(A\), which cancels in the ratio:

\[
f_\mathrm{th} = \epsilon\,\frac{4\lambda^2}{\pi D^2}\,\frac{B_\nu(T_\mathrm{tel})}{F_{\star,\nu}},
\]

with \(B_\nu\) the Planck function. \(B_\nu\) and \(F_{\star,\nu}\) are both per unit frequency, so
the conversion to photons cancels as well.

For a solar type star at 10 pc and \(D = 7\,\)m:

| λ [µm] | \(f_\mathrm{th}\) | \(f_\mathrm{zodi}\) |
|---|---|---|
| 1.5 | \(7\cdot10^{-12}\) | \(6\cdot10^{-10}\) |
| 1.6 | \(5\cdot10^{-11}\) | \(7\cdot10^{-10}\) |
| 1.7 | \(3\cdot10^{-10}\) | \(8\cdot10^{-10}\) |
| 1.8 | \(2\cdot10^{-9}\) | \(9\cdot10^{-10}\) |

The thermal background is negligible below ~1.7 µm, but beyond ~1.75 µm it dominates the
noise budget. For an Earth twin at 10 pc it increases \(\sigma\) by a factor ~1.6 at 1.8 µm.
The result scales linearly with \(\epsilon\) and depends strongly on \(T_\mathrm{tel}\).

!!! note
    \(\epsilon\) and \(T_\mathrm{tel}\) are currently hard coded in `WriteOutput.f`.
