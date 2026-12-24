<p align="center"><a href="https://kosmindx.github.io"><img src="https://raw.githubusercontent.com/KosmindX/KosmindX.github.io/main/assets/logo.png?v=4" width="220" alt="KosmindX"></a></p>

<h1 align="center">KosmindX</h1>
<p align="center"><b>AI for exploring space</b></p>
<p align="center">KosmindX brings together multimodal models, agents and robots to study the Moon, Mars and the deep sky.<br>We collect papers and public datasets for each direction.</p>
<p align="center"><a href="https://kosmindx.github.io"><b>Website</b></a> · <a href="https://github.com/KosmindX/KosmindX.github.io">Papers and datasets</a> · <a href="mailto:KosmindX@gmail.com">KosmindX@gmail.com</a></p>

| Direction | Focus |
|---|---|
| **Kosmind-MM** | Multimodal foundation models |
| **Kosmind-Agent** | Agents for science and missions |
| **Kosmind-Vision** | Planetary and deep-space vision |
| **Kosmind-Gen** | Generative AI and 3D worlds |
| **Kosmind-Rover** | Multimodal models that directly drive rovers, drones and robot arms |
| **Kosmind-Compute** | Running AI in space with little power and constant radiation |

## Ideas to try

**1. Would it know it is broken?** Satellites can take more photos than they can send home. An onboard model could send only its conclusion, such as "no wildfire here". If radiation has damaged that model, can it notice before people on the ground trust a wrong answer?

First experiment: flip random bits in a small open model that answers questions about satellite photos, count the answers that are fluent but wrong, then test whether about 20 photos with known answers can reveal the damage.

**2. Go, probe or stop?** A rover stuck in soft sand may never get out. When a small onboard multimodal model is unsure about the ground, can it look again or test the surface with a wheel before it commits?

First experiment: ask small open models to spot sand in [AI4Mars](https://zenodo.org/records/15995036) photos and say how sure they are, then compare them with an ordinary classifier.

[Read the full ideas](https://kosmindx.github.io/#ideas) or write to [KosmindX@gmail.com](mailto:KosmindX@gmail.com) to work on them with us.
