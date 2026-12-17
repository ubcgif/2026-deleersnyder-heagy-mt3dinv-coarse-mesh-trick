---
title: 'The coarse mesh that punches above its weight: a trick for 3D MT'
---

The wide range in frequencies, the large spatial extent, and high conductivity contrast make the conductive sphere in a resistive background a hard MT forward problem. In earlier work, we approximated time-domain electromagnetic data with coarse meshes, joined with the accuracy of simplified physics analytical models [@deleersnyder2026slob]. Here, we explore to what extent we can model the response of the conductive sphere on the coarse mesh, with only the homogeneous background analytical model to calibrate the result. We approximate the full response $\mathscr{F}_{3D}(\mathbf{m})$ with

```{math}
:label: eq-calibration
\widetilde{\mathscr{F}}_{3D}(\mathbf{m}) = \frac{\mathscr{F}_{ana}(\mathbf{m}_{bg})}{\mathscr{F}_{3D,C}(\mathbf{m}_{bg})}\,\mathscr{F}_{3D,C}(\mathbf{m}),
```

where $\mathscr{F}_{ana}(\mathbf{m}_{bg})$ is the evaluation of the homogeneous background $\mathbf{m}_{bg}$ with the analytical model, and $\mathscr{F}_{3D,C}$ is the evaluation on a coarse mesh, which does not necessarily generate accurate results in absolute terms. The approximation is exact in two limits: (1) when you evaluate the homogeneous background in $\mathbf{m}$, and (2) when you refine $\mathscr{F}_{3D,C}$ in such a way it becomes exact.

We use SimPEG's TreeMesh to construct the coarse mesh. We used 7 088 cells ranging from 125 m cells up to 2 000 m cells, and used the spatial dimensions as in [](#fig-mt-results)A. It takes 106 seconds to run two coarse mesh evaluations (background and sphere models) and compute the analytic at all 71 frequencies on Apple's M1 chip MacBook Pro (2021). To tackle the discretization problem and to represent a sphere on rectangular cells, we used harmonic averaging [@stutters2026]. In [](#fig-mt-results)B, we show the modeling error in terms of total RMS error, summed for all data, for 3% noise and a noise floor of $10^{-5}$ mV/(km·nT). The calibrated result [](#eq-calibration) follows the coarse mesh result for low frequencies, switches to a more accurate combination of the two individually in the mid-range, and approximates the analytical, homogeneous result for high frequencies (at which the sphere lies deeper than the skin depth). When comparing the modeling error (in % this time) for different frequencies and receiver locations (see [](#fig-mt-results)C), we observe a consistent error (between 2–3.25%) right above the sphere and for most frequency ranges, except for the highest frequencies because this is where the solution approaches the homogeneous halfspace.

:::{figure} figures/mt3dinv-fig1.png
:label: fig-mt-results
:alt: Three panels: (A) a coarse octree mesh with the sphere outlined, (B) RMS against frequency for the analytical, coarse and calibrated responses, (C) maximum modelling error in percent against distance for several frequencies.

(A) Coarse mesh with 7088 cells, finest cell = 125 m. (B) Modeling error (separate components vs after calibration). (C) Spatial and spectral distribution of modelling error.
:::

The modeling error for the calibrated result, however, depends on the mesh used. We expect a reduction in the modeling error if finer meshes are being used. In [](#fig-mt-meshes), we observe a convergence, as expected, in the low frequency range. In the mid-frequency range (the induction range) all meshes overshoot the response, because all discretizations fail to model the eddy currents that only occur in the thin shell of the sphere ($\delta = 503\sqrt{0.1\,\Omega\cdot\text{m}/500\,\text{Hz}} \approx 7.11$ m). The smallest cell size needed is around $2\delta$, yielding a minimum OcTree mesh of 3+ million cells, which we do not attempt on the aforementioned machine. We hypothesize that the 125 m cell size mesh does slightly better in that induction range due to cancellation of modeling error biases. The calibration cancels the modeling error each coarse mesh suffers from in the high frequency range.

:::{figure} figures/mt3dinv-fig2.png
:label: fig-mt-meshes
:alt: RMS modelling error against frequency for six coarse meshes, from 7k to 89k cells.

Modeling errors (RMS) for different refined coarse meshes, from a minimum cell size of 125 m (7k cells) to extra refinements near the receivers (89k cells).
:::
