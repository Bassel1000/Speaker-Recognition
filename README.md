<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/banner-light.svg" />
  <img alt="SPEAKER RECOGNITION — Neo-Pharaonic Cyber-Cartouche" src="./.github/assets/banner-dark.svg" width="100%" />
</picture>

<br />

![Python](https://img.shields.io/badge/Python-Audio%20ML-0d1017?style=for-the-badge&labelColor=d4a843&logoColor=0d1017&logo=python)
![Signal](https://img.shields.io/badge/Signal-MFCC%20%26%20DSP-0d1017?style=for-the-badge&labelColor=d4a843&logoColor=0d1017&logo=scikitlearn)
[![Portfolio](https://img.shields.io/badge/Portfolio-bassel1000.github.io-0d1017?style=for-the-badge&labelColor=d4a843&logoColor=0d1017&logo=google-chrome)](https://bassel1000.github.io/)

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/plaque-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/plaque-light.svg" />
  <img alt="Acoustic feature extraction and machine learning pipeline for automated speaker identification and voice verification." src="./.github/assets/plaque-dark.svg" width="100%" />
</picture>

<p>
  <a href="#overview"><b>I · Overview</b></a> ·
  <a href="#features"><b>II · Features</b></a> ·
  <a href="#requirements"><b>III · Requirements</b></a> ·
  <a href="#installation"><b>IV · Installation</b></a> ·
  <a href="#usage"><b>V · Usage</b></a> ·
  <a href="#code-overview"><b>VI · Code Overview</b></a> ·
  <a href="#acknowledgements"><b>VII · Acknowledgements</b></a>
</p>

</div>

<br />

<a id="overview"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-overview-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-overview-light.svg" />
  <img alt="I · Overview" src="./.github/assets/sec-overview-dark.svg" width="100%" />
</picture>

This project is a simple speaker recognition application that uses machine learning to identify speakers from audio recordings. The application is built with Python and utilizes various libraries for audio processing and visualization.

<br />

<a id="features"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-features-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-features-light.svg" />
  <img alt="II · Features" src="./.github/assets/sec-features-dark.svg" width="100%" />
</picture>

- Record audio and identify the speaker.
- Import WAV files and identify the speaker.
- Visualize audio spectrum during recording.

<br />

<a id="requirements"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-requirements-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-requirements-light.svg" />
  <img alt="III · Requirements" src="./.github/assets/sec-requirements-dark.svg" width="100%" />
</picture>

- Python 3.7 or higher.
- Required libraries: `numpy`, `matplotlib`, `librosa`, `scikit-learn`, `sounddevice`, `pyaudio`, `tkinter`, `scipy`

<br />

<a id="installation"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-installation-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-installation-light.svg" />
  <img alt="IV · Installation" src="./.github/assets/sec-installation-dark.svg" width="100%" />
</picture>

1. Clone the repository:

    ```sh
    git clone https://github.com/yourusername/speaker-recognizer.git
    cd speaker-recognizer
    ```

2. Install the required Python libraries:

    ```sh
    pip install -r requirements.txt
    ```

3. Ensure you have the following files in the project directory:

    - `microphone.ico`
    - `background.png`
    - `background2.png`
    - `img0.png`
    - `img1.png`
    - `img2.png`

4. Create a directory named `Voices` in the project directory. This folder should contain WAV files for training the model. The filenames should start with the speaker's name (e.g., `alice_01.wav`, `bob_02.wav`).

<br />

<a id="usage"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-usage-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-usage-light.svg" />
  <img alt="V · Usage" src="./.github/assets/sec-usage-dark.svg" width="100%" />
</picture>

1. **Run the Application:**

    ```sh
    python main.py
    ```

2. **Main Window:**
    - Click on the microphone icon to start recording.
    - Click on the upload icon to import a WAV file.

3. **Recording Interface:**
    - Recording starts automatically after a 1-second delay.
    - The predicted speaker is displayed after recording.
    - The audio spectrum is visualized in real-time.

<br />

<a id="code-overview"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-code-overview-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-code-overview-light.svg" />
  <img alt="VI · Code Overview" src="./.github/assets/sec-code-overview-dark.svg" width="100%" />
</picture>

- `main.py`: Main application script.
- `Voices/`: Directory containing training audio files.
- `extract_features()`: Function to extract features from audio files.
- `import_wav()`: Function to import a WAV file and identify the speaker.
- `change_colors()`: Function to switch to the recording interface and start recording.

### Training the Model

The model is trained using the K-Nearest Neighbors (KNN) algorithm. Training data is loaded from the `Voices` directory. MFCC features are extracted from the audio files for training.

### Example Training Data Structure

```
Voices/
├── alice_01.wav
├── alice_02.wav
├── bob_01.wav
└── bob_02.wav
```

<br />

<a id="acknowledgements"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-acknowledgements-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-acknowledgements-light.svg" />
  <img alt="VII · Acknowledgements" src="./.github/assets/sec-acknowledgements-dark.svg" width="100%" />
</picture>

This project uses the following open-source libraries:

- [librosa](https://librosa.org/)
- [scikit-learn](https://scikit-learn.org/)
- [sounddevice](https://python-sounddevice.readthedocs.io/)
- [pyaudio](http://people.csail.mit.edu/hubert/pyaudio/)
- [tkinter](https://docs.python.org/3/library/tkinter.html)
- [matplotlib](https://matplotlib.org/)

<br />

<div align="center">

<a href="https://bassel1000.github.io/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/footer-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./.github/assets/footer-light.svg" />
    <img alt="Crafted in Egypt · bassel1000.github.io" src="./.github/assets/footer-dark.svg" width="100%" />
  </picture>
</a>

</div>
