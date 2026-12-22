# 👁️ Ioannis Kalfas · Computer Vision Engineer

> *Teaching machines to see: from neurons, to insects, to satellites.*

[![Portfolio](https://img.shields.io/badge/Portfolio-kalfasyan.github.io-0a6c86?style=flat-square)](https://kalfasyan.github.io)
[![CV](https://img.shields.io/badge/CV-PDF-0a6c86?style=flat-square)](https://kalfasyan.github.io/docs/Kalfas_Ioannis_Resume.pdf)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-kalfasyan-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kalfasyan/)
[![Google Scholar](https://img.shields.io/badge/Scholar-9_papers-4285F4?style=flat-square&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=WXHakDkAAAAJ&hl=en)
[![Bluesky](https://img.shields.io/badge/Bluesky-kalfasyan-1185FE?style=flat-square&logo=bluesky&logoColor=white)](https://bsky.app/profile/kalfasyan.bsky.social)

I'm a **computer vision engineer and PhD** with **11 years of experience** building deep vision models and the systems that run them: classification, detection, segmentation and neural image compression, deployed in the cloud, on the edge and on embedded hardware. I started in **vision neuroscience**, then applied vision to industry, to **field cameras** for insect monitoring, to **satellite imagery**, and from January 2027 to **multispectral sensors**. I care about shipping: deployment, MLOps and DevOps have been part of every role.

- 🌈 **Next:** Senior Computer Vision Engineer at [Spectricity](https://www.spectricity.com/) from January 2027, working on the image-processing pipeline that combines RGB with miniaturized multispectral sensors
- 🛰️ **2024–2026:** R&D Engineer at [VITO Remote Sensing](https://remotesensing.vito.be/), compressing satellite images on the edge with [CORSA](https://blog.vito.be/remotesensing/democratising-eo-intelligence-corsa-and-major-tom-now-live-on-terrascope) (VQ-VAE) and building MLOps tools for GPU clusters; before that, cloud segmentation and global 10 m land-cover maps for the Copernicus [LCFM](https://land.copernicus.eu/en/news/lcfm-a-new-chapter-in-global-land-cover-monitoring) project (€11M)
- 🌊 **2026:** [ECMWF Code for Earth](https://codeforearth.ecmwf.int) with [Project Atlantis](https://github.com/opageo/atlantis), an ML-ready flood-observation archive
- ⛏️ **Building in my own time:** [CityCore](https://github.com/kalfasyan/citycore) and [selfhostit](https://selfhostit.org/)

## ✨ Featured projects

### ⛏️ [CityCore](https://github.com/kalfasyan/citycore): drill a core sample of any city

**All of a city's public data in one friendly map for the people who live there.** Click any spot and drill down: weather above it, what's built on it, the rules on paper, floods and soil below it, and the nearest toilet, playground or bus stop within a 15-minute walk. Live for Leuven, in English, Dutch and French, with no account and no tracking.

<a href="https://kalfasyan.github.io/citycore/"><img src="images/citycore.jpg" alt="The CityCore cityScore map over Leuven" width="640"></a>

- 🎯 **cityScore:** a 0–100 score for any spot, weighted by what matters to you · 🧭 **My routes:** walks, hikes and rides with climb profiles and GPX
- 🌍 **Any city:** a city is one config file · 🧰 the same data as JSON from a Node library and CLI
- Built on OpenStreetMap, Copernicus, ESA WorldCover, Open-Meteo, Leaflet and Valhalla

[**▶ Open the Leuven map**](https://kalfasyan.github.io/citycore/) · [One-minute trailer](https://kalfasyan.github.io/citycore/trailer.html) · [Bring it to your city](https://github.com/kalfasyan/citycore/blob/main/docs/NEW-CITY.md)

### 🏠 [selfhostit](https://selfhostit.org/): small apps you run at home

A family of free, MIT-licensed household apps that run on **your own hardware**, from a Raspberry Pi to a NAS: no subscriptions, no cloud accounts, no tracking. I own the whole stack, from product design to release engineering.

| App | What it does |
|:--|:--|
| 💸 [Splitwiz](https://github.com/selfhostit/splitwiz) | Split shared costs with a partner or roommate |
| 🗳️ [should-we](https://github.com/selfhostit/should-we) | Weigh options together and get one ranking |
| 🌸 [Flowy](https://github.com/selfhostit/flowy) | Private period and cycle tracker, works offline |
| 🥗 [Troye](https://github.com/selfhostit/troye) | Calorie tracker; food photos read by a vision model on your own GPU |
| 🛒 [Shoppa](https://github.com/selfhostit/shoppa) | Shared shopping list with barcode scanning |
| 📅 [Calio](https://github.com/selfhostit/calio) | One household calendar, subscribable from any calendar app |

<details>
<summary><strong>🧱 How it's built</strong></summary>

* Every app grows from **[plasto](https://github.com/selfhostit/plasto)**, my open template with sign-in, a database, realtime sync, push notifications, scheduled jobs, nightly backups and an installable web app (**Go · PocketBase · Svelte 5 · Tailwind**, plus Python workers for ML).
* A **one-line installer** sets up Docker, installs pinned, checksummed releases and keeps them updated. Images ship for **amd64, arm64 and armv7**.
* **Secure by default:** localhost behind Tailscale or a reverse proxy, unprivileged on a read-only filesystem, scanned with CodeQL, govulncheck, Grype and gitleaks, with signed build attestations.

</details>

### 🔬 Interactive demos

<table>
<tr>
<td width="33%" valign="top"><a href="https://fire-together.vercel.app"><img src="images/fire_together.jpg" alt="Fire Together: attention inside GPT-2"></a><br><b><a href="https://github.com/kalfasyan/fire-together">fire-together</a></b> · watch real neurons light up inside GPT-2 and vision transformers, layer by layer, in a guided lesson · <a href="https://fire-together.vercel.app">demo</a></td>
<td width="33%" valign="top"><a href="https://spektrify.vercel.app"><img src="images/spektrify.jpg" alt="spektrify viewer"></a><br><b><a href="https://github.com/kalfasyan/spektrify">spektrify</a></b> · browser viewer for multispectral and hyperspectral cubes: bands, spectra, 3D, preprocessing · <a href="https://spektrify.vercel.app">demo</a></td>
<td width="33%" valign="top"><a href="https://kalfasyan.github.io/eu-civ/"><img src="images/eu_civ.jpg" alt="EU Civ map"></a><br><b><a href="https://github.com/kalfasyan/eu-civ">eu-civ</a></b> · Europe as a Civilization-style hex map from real public data (325 cities, Eurostat, ESA WorldCover) · <a href="https://kalfasyan.github.io/eu-civ/">live map</a></td>
</tr>
</table>

## 🧰 Tools I maintain

| Tool | What it does | ⭐ |
|:--|:--|:--|
| [**desto**](https://github.com/kalfasyan/desto) | Web dashboard and CLI for running and scheduling scripts in tmux sessions | ![](https://img.shields.io/github/stars/kalfasyan/desto?style=flat-square&label=) |
| [**vresto**](https://github.com/kalfasyan/vresto) | Copernicus Sentinel browser: map search, OData/STAC, band views, CLI and Python API | ![](https://img.shields.io/github/stars/kalfasyan/vresto?style=flat-square&label=) |
| [**plakakia**](https://github.com/kalfasyan/plakakia) | Fast image tiling for object-detection and segmentation datasets | ![](https://img.shields.io/github/stars/kalfasyan/plakakia?style=flat-square&label=) |
| [**filoma**](https://github.com/kalfasyan/filoma) | Profile and validate large file and image datasets before ML pre-processing | ![](https://img.shields.io/github/stars/kalfasyan/filoma?style=flat-square&label=) |
| [**Home Surveillance**](https://github.com/kalfasyan/Home_Surveillance_with_Python) | Motion detection on a Raspberry Pi with OpenCV, Flask streaming and alerts | ![](https://img.shields.io/github/stars/kalfasyan/Home_Surveillance_with_Python?style=flat-square&label=) |

## 🧭 Career at a glance

*One thread: computer vision, applied to a new kind of image at each step.*

| Years | Vision domain | Role & highlights |
|:--|:--|:--|
| 2027– | 🌈 **Spectral sensing** | **Senior Computer Vision Engineer**, Spectricity · RGB and multispectral image-processing pipelines for miniaturized sensors in consumer and industrial devices |
| 2024–2026 | 🛰️ **Satellite imagery** | **R&D Engineer**, VITO · Cloud segmentation and global 10 m land cover for Copernicus (2024–26), then neural image compression (VQ-VAE) for edge and on-board hardware (2026) |
| 2018–2024 | 🐞 **Field & agri-food imaging** | **PhD + Postdoc**, KU Leuven · Insect detection and classification from images and optical signals on Raspberry Pi devices, served through a production AWS platform; hyperspectral imaging |
| 2017–2018 | 🚀 **Industrial vision** | **Data Scientist**, Faktion · Computer vision for industrial clients (hackathon win with video activity recognition), predictive maintenance on sensor data |
| 2015–2017 | 🧠 **Biological vision** | **Doctoral Researcher**, KU Leuven · Deep CNNs as models of the primate visual cortex |

<details>
<summary><strong>🚢 Not just research: what I deployed and ran in each role</strong></summary>

| Where | What I deployed and ran |
|:--|:--|
| 🛰️ **VITO** (2024–26) | Global land-cover models in operation: inference across local, AWS and openEO, Spark/Hadoop pipelines, MLflow, package maintenance, output validation; then MLOps tools for experiment tracking and GPU-cluster jobs |
| 🐞 **Postdoc, KU Leuven** (2022–24) | An AWS-hosted image-classification, annotation and model-serving platform used by external companies; shared Git infrastructure across research teams; multi-terabyte data management |
| 🐞 **PhD, KU Leuven** (2018–22) | Deep-learning models on Raspberry Pi field devices (PhotoBox, flying-insect trap), connected to an AWS API built with FastAPI and Docker |
| 🚀 **Faktion** (2017–18) | End-to-end ML for industrial clients, with reusable feature-extraction and data-preparation workflows |
| 🏠 **Side projects** | CityCore (static site, offline test suite, data refresh jobs) · selfhostit (signed multi-arch images, automated releases, one-line installer, CI security scans) · desto |

</details>

## 🛠️ Tech stack

**Computer vision:** segmentation · classification · detection (YOLO) · neural image compression (VQ-VAE) · multispectral & hyperspectral · OpenCV  
**Earth observation:** Sentinel · cloud screening · land-cover mapping · SAR & optical · openEO · Zarr/STAC  
**MLOps & data:** PyTorch · MLflow · Hydra · Pydantic · Spark · Hadoop · xarray  
**DevOps & web:** Docker · CI/CD · AWS · FastAPI · Linux · GPU clusters · Go · PocketBase · Svelte · JavaScript · Leaflet  

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=python,pytorch,sklearn,opencv,fastapi,docker,aws,linux,bash,go,svelte,tailwind,js,github,raspberrypi" />
  </a>
</p>

## 🗂️ Background

### 💼 Professional Experience
  
<details>
<summary><strong>🌈 Multispectral Imaging at Spectricity</strong> <em>(Senior Computer Vision Engineer; from January 2027)</em></summary>

Spectricity, an imec spin-off in Mechelen, builds low-cost, miniaturized multispectral sensors for smartphones, wearables and industrial devices. I join the computer vision team as a technical expert for the imaging pipeline:

- Improve the image-processing pipeline that combines RGB with multispectral sensing
- Combine classical image processing, machine learning and data analysis for calibration, auto-white balance and robustness
- Technical expert where hardware, software and algorithms meet, and technical contact for customers and partners

</details>

<details>
<summary><strong>🛰️ Computer Vision for Earth Observation at VITO</strong> <em>(R&D Engineer; 2024–2026)</em></summary>

One role in VITO's Remote Sensing unit, building deep vision models for satellite imagery:

- **Efficient vision on the edge (AGES team, 2026):** Optimized [CORSA](https://blog.vito.be/remotesensing/democratising-eo-intelligence-corsa-and-major-tom-now-live-on-terrascope), VITO's lightweight VQ-VAE satellite image compression model for edge devices, and designed custom MLOps tools for experiment tracking and on-prem GPU cluster job management
- **Global land cover (WorldCover & LCFM team, 2024–2026):** Developed cloud segmentation and land-cover classification models for the Copernicus [LCFM project](https://remotesensing.vito.be/services/copernicus-lcfm), producing annual global maps at 10 m
- Built distributed pipelines for multispectral satellite data with Hadoop, Spark and AWS, and inference workflows across local, AWS and openEO environments
- Contributed to EU Commission projects for sustainable development and climate change mitigation

</details>

<details>
<summary><strong>🌊 Project Atlantis at ECMWF Code for Earth</strong> <em>(with <a href="https://github.com/opageo">Stylianos Lagaras</a>; May–Aug 2026)</em></summary>

A scalable STAC/Zarr pipeline for ML-ready, multi-source flood inundation observations: harmonises **VIIRS**, **MODIS** (optical) and **GFM** (Sentinel-1 SAR) onto a common 1-arcmin grid, with a CLI, a Python API and a consolidated Zarr/STAC archive, plus a worked example on the 2024 Valencia floods. [Repository](https://github.com/opageo/atlantis)

🙏 **Mentors**, with thanks: [Gianpaolo Balsamo](https://github.com/gpbalsamo) (ERA5 and land-surface modelling), [Calum Baugh](https://github.com/calumbaugh) (hydrology), [Kenza Tazi](https://github.com/kenzaxtazi) (ML), [Andreas Grafberger](https://github.com/andreas-grafberger) (DevOps), all at ECMWF.

</details>

<details>
<summary><strong>🐞 Computer Vision for Insect Monitoring at KU Leuven</strong> <em>(PhD & Postdoc, Bioscience Engineering; 2018-2024)</em></summary>

*PhD Focus:* [Optical Insect Identification using AI](https://kuleuven.limo.libis.be/discovery/fulldisplay?docid=lirias3887120&context=SearchWebhook&vid=32KUL_KUL:Lirias&lang=en&search_scope=lirias_profile&adaptor=SearchWebhook&tab=LIRIAS&query=any%2Ccontains%2CLIRIAS3887120&offset=0)

*Postdoc:* Productized research by developing a production-ready API and web dashboard, bridging the gap between raw AI models and end-user accessibility. Led AI projects, mentored PhD researchers, and specialized in hyperspectral imaging.

- Deployed production API server on AWS serving AI models and tools to **external companies** via a web interface ([demo-setup](https://www.veed.io/view/5147995d-7dad-44e0-b3c7-fd91f16699f0?panel=showcase), [demo-interface](https://www.veed.io/view/8efbeae2-e421-456a-9b50-30c968bcdf3e?panel=showcase), [demo-label-tool](https://www.veed.io/view/0cc62395-a29e-41f0-82ff-6218e6b28400?panel=share))
- Built image-based insect detection and classification (sticky-plate photos, Raspberry Pi imaging station) and CNNs on optical wingbeat signals (see [insect-trap](https://gitlab.kuleuven.be/mebios-dl/research/3e200920/flying_insect_trap), [wbai](https://gitlab.kuleuven.be/mebios-dl/research/3e181051/wbai), [stickybugs-ai](https://gitlab.kuleuven.be/mebios-dl/research/3e181051/stickybugs-ai))
- Developed software tools for IoT devices, desktop systems, and cloud infrastructure (see [photobox](https://gitlab.kuleuven.be/mebios-dl/research/3e181051/photobox), [example publication](https://www.sciencedirect.com/science/article/pii/S1574954123000663))
  
Created the [`plakakia`](https://github.com/kalfasyan/plakakia) library | **5 publications** in high-impact journals

</details>

<details>
<summary><strong>🚀 Data Scientist at Faktion</strong> <em>(1 year; 2017-2018)</em></summary>

Computer vision POCs for industry clients, alongside predictive maintenance on sensor data (Bridgestone) and sales analytics (Aliaxis).

**Achievement:** 🏆 Won hackathon on [Activity Recognition](https://youtu.be/zQ45C3eU1sg?t=80) (Vinci Energies)

</details>

<details>
<summary><strong>🧠 Vision Neuroscience & Deep Learning at KU Leuven</strong> <em>(Doctoral Researcher; 2 years; 2015-2017)</em></summary>

Studied deep CNNs as models of the primate visual system: compared how CNNs, macaque inferotemporal neurons and human observers represent shape, and built models that predict neuronal responses to images from CNN activations.

Specialized in the deep learning components of all published research | **4 publications** in top neuroscience journals | Presented [my work](https://jov.arvojournals.org/article.aspx?articleid=2651681) at VSS conference (Florida, USA). List of papers below:  
* **The ventral visual pathway represents animal appearance over animacy, unlike human behavior and deep neural networks.** Bracci, S., Ritchie, J. B., Kalfas, I., & Op de Beeck, H. P. (2019). *The Journal of Neuroscience*, 39(33), 6513-6525. [DOI](http://dx.doi.org/10.1523/JNEUROSCI.1714-18.2019)

* **Representations of regular and irregular shapes by deep Convolutional Neural Networks, monkey inferotemporal neurons and human judgments.** Kalfas, I., Vinken, K., & Vogels, R. (2018). *PLOS Computational Biology*, 14(10), e1006557. [DOI](http://dx.doi.org/10.1371/journal.pcbi.1006557)

* **Representation of semantic similarity in the left intraparietal sulcus: functional magnetic resonance imaging evidence.** Neyens, V., Bruffaerts, R., Liuzzi, A. G., Kalfas, I., Peeters, R., Keuleers, E., Vogels, R., De Deyne, S., Storms, G., Dupont, P., & Vandenberghe, R. (2017). *Frontiers in Human Neuroscience*, 11, 402. [DOI](http://dx.doi.org/10.3389/fnhum.2017.00402)

* **Shape selectivity of middle superior temporal sulcus body patch neurons.** Kalfas, I., Kumar, S., & Vogels, R. (2017). *eNeuro*, 4(3). [DOI](http://dx.doi.org/10.1523/ENEURO.0113-17.2017)  

</details>  

### 🎓 Education
  
<details>
<summary><strong>🐞 PhD in Bioscience Engineering</strong> <em>(KU Leuven, Belgium 🇧🇪; 4 years; 2018-2022)</em></summary>

Successfully completed doctoral research with a focus on optical insect identification using signal processing and computer vision with AI/ML/DL

</details>

<details>
<summary><strong>🧠 PhD Research* - Neurophysiology Lab (vision)</strong> <em>(KU Leuven, Belgium 🇧🇪; 2 years; 2015-2017)</em></summary>

**Fulfilled requirements early, but exited programme*

Studied object and shape representations in the primate visual cortex and how they compare with deep convolutional networks

</details>

<details>
<summary><strong>🎓 MSc. Machine Learning</strong> <em>(KTH Royal Institute of Technology, Stockholm, Sweden 🇸🇪; 2015)</em></summary>

Specialized in Computational Neuroscience and Spiking Neural Networks  
[Thesis research](https://kth.diva-portal.org/smash/record.jsf?pid=diva2%3A868833&dswid=-157) simulating neocortical structures using [NEST simulator in Python](https://nest-simulator.readthedocs.io/en/stable/index.html)

</details>

<details>
<summary><strong>🎓 BSc. Computer Science</strong> <em>(Aristotle University of Thessaloniki, Greece 🇬🇷; 2013)</em></summary>

Built a solid foundation in computing theory and educational information systems

</details>

## 📬 Contact

🌱 I'm always interested to learn about how computer vision and AI can improve our lives.  
💬 To reach out, send an email at kalfasyan[at]gmail[dot]com  
🔗 Check my [linktr.ee](https://linktr.ee/kalfasyan)  
  
📚 Researcher profiles:  
🧬 [orcid](https://orcid.org/0000-0002-9957-1502)  
🔬 [scholar](https://scholar.google.com/citations?user=WXHakDkAAAAJ&hl=en)  
📖 [researchgate](https://www.researchgate.net/profile/Ioannis-Kalfas-2)  
  
🌐 Stay connected through the following social media channels: [bluesky](https://bsky.app/profile/kalfasyan.bsky.social), [linkedin](https://www.linkedin.com/in/kalfasyan/), [github](https://github.com/kalfasyan/)
