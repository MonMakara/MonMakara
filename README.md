<div align="center">

<!-- Header Wave Banner -->
<svg width="1200" height="220" viewBox="0 0 1200 220" fill="none" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <linearGradient id="bg" x1="0" y1="0" x2="1200" y2="220" gradientUnits="userSpaceOnUse">
      <stop offset="0%" stop-color="#0F2027" />
      <stop offset="50%" stop-color="#203A43" />
      <stop offset="100%" stop-color="#2C5364" />
    </linearGradient>
    <linearGradient id="accent" x1="0" y1="0" x2="1200" y2="0" gradientUnits="userSpaceOnUse">
      <stop offset="0%" stop-color="#38BDF8" stop-opacity="0.25" />
      <stop offset="50%" stop-color="#2DD4BF" stop-opacity="0.35" />
      <stop offset="100%" stop-color="#38BDF8" stop-opacity="0.20" />
    </linearGradient>
  </defs>

  <!-- Rounded Gradient Background -->
  <rect width="1200" height="220" rx="16" fill="url(#bg)" />

  <!-- Subtle Decorative Wave -->
  <path d="M0 165 C 240 120, 420 215, 700 160 C 920 118, 1080 185, 1200 150 L 1200 220 L 0 220 Z" fill="url(#accent)" />

  <!-- Subtle Neural-Network Nodes (Left & Right) -->
  <g stroke="#7DD3FC" stroke-opacity="0.22" stroke-width="1.5">
    <line x1="90" y1="55" x2="175" y2="95" />
    <line x1="175" y1="95" x2="115" y2="155" />
    <line x1="90" y1="55" x2="115" y2="155" />
    <line x1="1030" y1="65" x2="1115" y2="105" />
    <line x1="1115" y1="105" x2="1055" y2="160" />
    <line x1="1030" y1="65" x2="1055" y2="160" />
  </g>
  <g fill="#7DD3FC" fill-opacity="0.45">
    <circle cx="90" cy="55" r="4.5" />
    <circle cx="175" cy="95" r="4" />
    <circle cx="115" cy="155" r="3.5" />
    <circle cx="1030" cy="65" r="4" />
    <circle cx="1115" cy="105" r="4.5" />
    <circle cx="1055" cy="160" r="3.5" />
  </g>

  <!-- Title & Subtitle -->
  <text x="600" y="102" text-anchor="middle" fill="#FFFFFF" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="52" font-weight="700" letter-spacing="1">
    Mon Makara
  </text>
  <text x="600" y="142" text-anchor="middle" fill="#CBD5E1" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="20" font-weight="400">
    Data Science &amp; Engineering  •  Royal University of Phnom Penh
  </text>
</svg>

<h3>Building practical, reproducible Machine Learning, Deep Learning & Computer Vision projects</h3>

<p>
  <a href="mailto:makaramun2@gmail.com">
    <img src="https://img.shields.io/badge/Email-makaramun2%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://www.linkedin.com/in/mon-makara-70b951367/">
    <img src="https://img.shields.io/badge/LinkedIn-Mon%20Makara-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/MonMakara">
    <img src="https://img.shields.io/badge/GitHub-MonMakara-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
</p>

</div>

---

## ✨ About Me

I'm **Mon Makara**, a **Data Science & Engineering** student at the **Royal University of Phnom Penh**. I use GitHub to build end-to-end AI/ML projects, sharpen my engineering skills through real experiments, and share clean, reproducible open-source work for others to learn from and reuse.

<table>
  <tr>
    <td width="50%" valign="top">
      <b>🎓 Education</b><br/><br/>
      <b>B.S. in Data Science & Engineering</b><br/>
      <i>Royal University of Phnom Penh</i><br/><br/>
      Focus areas: Machine Learning, Deep Learning, Computer Vision, Statistics, and Data Engineering.
    </td>
    <td width="50%" valign="top">
      <b>🧭 Focus & Roadmap</b><br/><br/>
      ✅ <b>Traditional ML</b> — Pipelines, CV, distribution shift<br/>
      ✅ <b>Deep Learning & CV</b> — PyTorch, YOLO, TrOCR<br/>
      🔄 <b>Unsupervised & NLP</b> — Clustering, Khmer NLP<br/>
      🚀 <b>GenAI & MLOps</b> — Local RAG, APIs, ML workflows
    </td>
  </tr>
</table>

---

## 🚀 Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🚗 <a href="https://github.com/MonMakara/LicensePlate-Detection-Recognition">LicensePlate-Detection-Recognition</a></h3>
      <p>Two-stage local Cambodian license plate detector (<b>YOLOv8s</b>) + fine-tuned <b>TrOCR</b> plate-number reader that ignores Khmer/English province text.</p>
      <p>
        <img src="https://img.shields.io/badge/mAP@50-1.0000-2EA043?style=flat-square" />
        <img src="https://img.shields.io/badge/OCR%20Exact%20Match-97.96%25-0969DA?style=flat-square" />
        <img src="https://img.shields.io/badge/Char%20Acc-99.73%25-8250DF?style=flat-square" />
      </p>
      <sub>PyTorch • Ultralytics YOLO • Transformers • OpenCV • EasyOCR</sub>
    </td>
    <td width="50%" valign="top">
      <h3>🍓 <a href="https://github.com/MonMakara/Fruits-Classification">Fruits-Classification</a></h3>
      <p>5-class fruit image classifier comparing a custom PyTorch CNN against fine-tuned <b>ResNet18</b> & <b>MobileNetV2</b>, with MD5 duplicate leakage removal.</p>
      <p>
        <img src="https://img.shields.io/badge/Test%20Accuracy-95.00%25-2EA043?style=flat-square" />
        <img src="https://img.shields.io/badge/Macro%20F1-0.9501-0969DA?style=flat-square" />
      </p>
      <sub>PyTorch • Torchvision • Scikit-learn • Pillow</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📉 <a href="https://github.com/MonMakara/Customer-Churn-Prediction">Customer-Churn-Prediction</a></h3>
      <p>Binary churn modeling on 505k subscription records; diagnosed train-test distribution shift and trained <b>HistGradientBoosting</b> on a stratified split.</p>
      <p>
        <img src="https://img.shields.io/badge/Test%20Accuracy-93.55%25-2EA043?style=flat-square" />
        <img src="https://img.shields.io/badge/Macro%20F1-0.9335-0969DA?style=flat-square" />
      </p>
      <sub>Scikit-learn • Pandas • Seaborn • Joblib</sub>
    </td>
    <td width="50%" valign="top">
      <h3>❤️ <a href="https://github.com/MonMakara/Heart-Disease-Prediction">Heart-Disease-Prediction</a></h3>
      <p>Compared 7 classifiers with leak-free pipelines and permutation importance after removing 723 duplicate records (best: <b>Logistic Regression</b>).</p>
      <p>
        <img src="https://img.shields.io/badge/Test%20Accuracy-88.52%25-2EA043?style=flat-square" />
        <img src="https://img.shields.io/badge/Macro%20F1-0.8851-0969DA?style=flat-square" />
      </p>
      <sub>Scikit-learn • Pandas • Matplotlib • Seaborn</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3>🎓 <a href="https://github.com/MonMakara/Student_Performance_Prediction">Student_Performance_Prediction</a></h3>
      <p>Dual regression (<b>Linear Regression</b>) and classification (<b>SVM</b>) workflows with 5-fold cross-validation and permutation feature importance.</p>
      <p>
        <img src="https://img.shields.io/badge/Regression%20RMSE-4.22-0969DA?style=flat-square" />
        <img src="https://img.shields.io/badge/Classification%20Acc-77.00%25-2EA043?style=flat-square" />
      </p>
      <sub>Scikit-learn • Pandas • Seaborn • Joblib</sub>
    </td>
  </tr>
</table>

---

## 🛠️ Tech Stack

<div align="center">

**Core & Environments**  
![Python](https://img.shields.io/badge/Python-0F2027?style=for-the-badge&logo=python&logoColor=3776AB)
![Jupyter](https://img.shields.io/badge/Jupyter-0F2027?style=for-the-badge&logo=jupyter&logoColor=F37626)
![Linux](https://img.shields.io/badge/Linux-0F2027?style=for-the-badge&logo=linux&logoColor=FCC624)
![Git](https://img.shields.io/badge/Git-0F2027?style=for-the-badge&logo=git&logoColor=F05032)
![Conda](https://img.shields.io/badge/Miniforge%20%2F%20Conda-0F2027?style=for-the-badge&logo=anaconda&logoColor=44A833)

**Machine Learning & Data**  
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-0F2027?style=for-the-badge&logo=scikitlearn&logoColor=F7931E)
![Pandas](https://img.shields.io/badge/Pandas-0F2027?style=for-the-badge&logo=pandas&logoColor=FFFFFF)
![NumPy](https://img.shields.io/badge/NumPy-0F2027?style=for-the-badge&logo=numpy&logoColor=4DABCF)
![Matplotlib](https://img.shields.io/badge/Matplotlib-0F2027?style=for-the-badge&logo=plotly&logoColor=4C72B0)
![Seaborn](https://img.shields.io/badge/Seaborn-0F2027?style=for-the-badge&logoColor=4C72B0)

**Deep Learning & Computer Vision**  
![PyTorch](https://img.shields.io/badge/PyTorch-0F2027?style=for-the-badge&logo=pytorch&logoColor=EE4C2C)
![Hugging Face](https://img.shields.io/badge/Transformers-0F2027?style=for-the-badge&logo=huggingface&logoColor=FFD21E)
![Ultralytics](https://img.shields.io/badge/Ultralytics%20YOLO-0F2027?style=for-the-badge&logo=yolo&logoColor=00FFFF)
![OpenCV](https://img.shields.io/badge/OpenCV-0F2027?style=for-the-badge&logo=opencv&logoColor=5C3EE8)
![CUDA](https://img.shields.io/badge/NVIDIA%20CUDA-0F2027?style=for-the-badge&logo=nvidia&logoColor=76B900)

</div>

---

## 📊 GitHub Activity

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=MonMakara&show_icons=true&theme=transparent&hide_border=true&title_color=2C5364&icon_color=0969DA&text_color=6E7781" alt="GitHub Stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=MonMakara&layout=compact&theme=transparent&hide_border=true&title_color=2C5364&text_color=6E7781" alt="Top Languages" />
</div>

---

<div align="center">
  <p>💬 Always happy to connect, collaborate on open-source ML projects, or exchange ideas!</p>
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=90&section=footer" width="100%" />
</div>
