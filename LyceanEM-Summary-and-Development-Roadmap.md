
<html>
<body>
<!--StartFragment--><!-- obsidian --><h1 data-heading="LyceanEM">LyceanEM</h1>
<p>Last updated Dec 21, 2026</p>
<h2 data-heading="About LyceanEM">About LyceanEM</h2>
<p>LyceanEM is an open-source Python package that models electromagnetic propagation and scattering for antenna arrays on real platforms, in the frequency and time domains. It is built for three kinds of work:</p>
<ul>
<li><strong>Power beaming and interference:</strong> fields from a transmitting aperture at receivers anywhere from the near field to thousands of kilometres away, including space-based solar power links, with blockage and reflections from the surroundings.</li>
<li><strong>Antenna arrays on any platform:</strong> rapid virtual prototyping, with the pattern of every element as installed and beams for any weights without running the model again.</li>
<li><strong>Radar cross section (RCS):</strong> monostatic and multistatic scattering from meshed targets, with multiple bounces.</li>
</ul>
<p>Every model works on arbitrary triangle meshes, such as aircraft, satellites, buildings and shaped reflectors. Rays decide what each surface sees, and the exact fields of the physical optics (PO) currents on every sample are integrated. Results therefore hold in the near field and stay fast on large, sparse scenes.</p>
<p>One set of kernels runs through <a href="https://github.com/mitsuba-renderer/drjit" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://github.com/mitsuba-renderer/drjit" data-tooltip-position="top">Dr.Jit</a> on NVIDIA graphics processing units (GPUs), Apple Silicon and any central processing unit (CPU), or on plain NumPy. Nothing needs compiling.</p>
<h2 data-heading="What release 0.2.2 can do">What release 0.2.2 can do</h2>
<p>Release 0.2.2 is the current release on PyPI, for Python 3.11 to 3.15 on Linux, Windows and macOS. Each model is one function call:</p>

Task | Function | Result
-- | -- | --
Far-field pattern of an antenna on its platform | lem.farfield | FarfieldPattern
Pattern of every element as installed | lem.element_farfields | ElementPatterns
Beam weights, and the best directivity in each direction | lem.beamforming | weights, DirectivityMap
Fields at points, from the near field to thousands of kilometres | lem.scattering | FieldAtPoints
Coupling between antennas | lem.coupling | CouplingMatrix
Aperture projection: the directivity a platform allows | lem.aperture_projection | ApertureProjection
Monostatic and multistatic RCS | lem.monostatic_rcs, lem.multistatic_rcs | ScatteringMatrix, MultistaticScatteringMatrix
Time-domain channels | lem.time_domain.scattering | TimeSeries
Holographic beamforming on metasurfaces | lem.holographic_beamforming | HolographicProfile

Surfaces can be a perfect electric conductor (PEC), a surface impedance, a tensor impedance or a layer stack, set per surface or per triangle. Edge currents and creeping waves on PEC bodies are switched on through `lem.Physics`. The default is PO on PEC, the fastest path.

Scripts written for LyceanEM 0.1 still run through 0.2, with deprecation warnings that name each replacement. Those wrappers will be removed in 0.3.

## Installing and first steps

Install from PyPI or conda. The plain install runs anywhere on the NumPy engine; the options add the GPU engine, plotting and meshing.

```console
pip install lyceanem                 # NumPy engine, runs anywhere
pip install "lyceanem[gpu]"          # adds Dr.Jit and Mitsuba 3 (GPUs and fast CPUs)
pip install "lyceanem[viz]"          # adds PyVista and meshio (plots and mesh files)
pip install "lyceanem[all]"          # everything, including gmsh
conda install -c lyceanem -c conda-forge lyceanem
```

To check an installation, run `python -m lyceanem`. It prints the version and the engines that start, and compares a small model with theory on each engine.

A first model, the far-field pattern of an aperture on an unmanned aerial vehicle (UAV) at 10 GHz:

```python
import lyceanem as lem

body, aperture = lem.data.uav_demo(aperture_spacing=0.015)
antenna = lem.Antenna(aperture=aperture, structure=body)
pattern = lem.farfield(antenna, excitation=lem.Uniform((0, 1, 0), frame="local"),
                       grid=lem.SphericalGrid.regular(2.0), frequency=10e9)
print(f"{pattern.max_directivity():.1f} dBi")
pattern.plot().show()
```

<html>
<body>
<!--StartFragment--><!-- obsidian --><p>Units are SI (metres, hertz, watts), and angles are in degrees in arguments named <code>*_deg</code>.</p>
<h2 data-heading="Documentation, examples and getting help">Documentation, examples and getting help</h2>
<p>The documentation covers everything in the release; the issue tracker is the place for questions and bugs.</p>

Resource | What it holds
-- | --
Documentation | Installation, a user guide, the theory with references, the API, and a migration guide from 0.1
Examples gallery | 15 worked examples, from aperture projection and array beamforming to RCS, a space-to-ground link, surface materials and holographic metasurfaces
REFERENCES.md | The published source behind each algorithm, and the test that checks it
Issues | Questions, bug reports and feature requests
LyceanEM.com | Release announcements and blog posts


<p>When reporting a bug, include the output of <code>python -m lyceanem</code> and the smallest script that shows the problem.</p><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><!-- obsidian --><h2 data-heading="Development roadmap">Development roadmap</h2>
<p>The next upgrade lets waves pass through materials such as walls, the ground and dielectric lenses. It also extends edge currents and creeping waves from PEC to any material. None of it is in a release yet: the shared material layer is written and tested, and the three feature groups that build on it are planned.</p>

<img width="2024" height="1161" alt="LyceanEM roadmap: three planned feature groups, transmission, edge currents on materials and creeping waves on materials, each built on a shared material layer that is written and tested" src="https://github.com/user-attachments/assets/cb8551db-b83e-4e9f-8346-82ff24ae7161" />

<p>The planned features and how they fit together. A solid outline marks work that is written and tested but not yet merged; dashed outlines mark planned work.</p>

Feature group | What it adds | Status
-- | -- | --
Shared material layer | One description of every surface material against the tangential wavenumber, used by every group below. Materials: PEC, Impedance, TensorImpedance, LayerStack, and TabulatedStack for measured or simulated reflection data | Written and tested, not yet merged
Transmission | Thin walls, sheets, glazing and radomes; the ground and other half-spaces; thick walls and dielectric bodies; a lens prototyping toolkit; pass-through surfaces | Planned
Edge currents on materials | Impedance, coated and absorber edges, and junctions between materials; edges lit by every scattering order; rims of thin walls and of lossy or high-index bodies | Planned
Creeping waves on materials | Impedance and coated convex bodies; the impedance seen at grazing incidence, taken from the material layer; a warning on coatings that guide a surface wave | Planned

<!--EndFragment-->
</body>
</html>

<p>Each feature is checked against exact solutions, such as a dipole above soil and a ball lens, before it is released. The full roadmap, with the planned interface, expected accuracy and references, is on the Roadmap page. Comments on it are welcome in the issue tracker.</p>
<h2 data-heading="Contributing">Contributing</h2>
<p>Bug fixes, validation cases, examples and new physics are all welcome. For a larger change, such as work from the roadmap, open an issue first so the approach can be agreed. The <a href="https://github.com/LyceanEM/LyceanEM-Python/blob/master/docs/source/contributing.rst" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://github.com/LyceanEM/LyceanEM-Python/blob/master/docs/source/contributing.rst" data-tooltip-position="top">contributing guide</a> covers setup, where the code lives and how the documentation is built.</p>
<pre><code class="language-console">git clone https://github.com/LyceanEM/LyceanEM-Python.git
cd LyceanEM-Python
pip install -e ".[all,test,docs]"
pytest            # NumPy engine; the Dr.Jit tests run if it is installed
</code></pre>
<p>The main rules:</p>
<ul>
<li>Every formula cites its published source with a key from <code>REFERENCES.md</code>, and every new algorithm comes with a test that checks it.</li>
<li>New kernels are written once against the array interface and tested on NumPy in float64 and float32.</li>
<li>Public functions take keyword-only options, SI units and <code>*_deg</code> angles, and raise <code>lyceanem.errors</code> exceptions.</li>
<li>Each gallery example runs in about a minute on the NumPy engine.</li>
</ul>
<p>Pull requests run the tests on Python 3.11 to 3.15 on Linux, Windows and macOS. Every push to <code>master</code> that changes the package is released as the next 0.2.x on PyPI and conda.</p>
<h2 data-heading="Citing LyceanEM and licence">Citing LyceanEM and licence</h2>
<p>If you use LyceanEM in academic work, please cite:</p>
<p>T. G. Pelham, <a href="https://doi.org/10.21105/joss.05234" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://doi.org/10.21105/joss.05234" data-tooltip-position="top">LyceanEM: A python package for virtual prototyping of antenna arrays, time and frequency domain channel modelling</a>, Journal of Open Source Software 8(86), 5234 (2023).</p>
<pre><code class="language-bibtex">@article{Pelham2023,
  author  = {Pelham, Timothy G.},
  title   = {{LyceanEM}: A python package for virtual prototyping of antenna arrays, time and frequency domain channel modelling},
  journal = {Journal of Open Source Software},
  year    = {2023},
  volume  = {8},
  number  = {86},
  pages   = {5234},
  doi     = {10.21105/joss.05234}
}
</code></pre>
<p>The repository’s <code>CITATION.cff</code> gives the same citation for GitHub’s “Cite this repository” button. LyceanEM is released under the GNU General Public License version 3 (GPL-3.0); see <a href="https://github.com/LyceanEM/LyceanEM-Python/blob/master/LICENSE.txt" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://github.com/LyceanEM/LyceanEM-Python/blob/master/LICENSE.txt" data-tooltip-position="top">LICENSE.txt</a>.</p><!--EndFragment-->
</body>
</html>