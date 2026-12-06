# Post Disaster Damage Assessment (Flask + PyTorch)

A deep learning web application that compares pre-disaster and post-disaster satellite images using a Siamese U-Net (SiamUnet) and produces a colour-coded damage map.

![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Hugging Face Spaces](https://img.shields.io/badge/Hugging%20Face%20Spaces-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)

## About
Developed as a team project for the Software Project Management course at Nirma University.

- **Model training:** SiamUnet trained in PyTorch on the xView2 dataset (2,799 image pairs; 2,239 train / 560 validation), 256x256 inputs, Adam optimiser, cross-entropy loss, 50 epochs on a Kaggle GPU.
- **Web application:** a Flask app that loads the trained model, accepts a pre/post image pair, and shows the damage map, damage share per class and estimated damaged area in square metres from a ground-sampling-distance input.

## Damage classes
Background, No Damage, Minor Damage, Major Damage, Destroyed.

## Results (validation set)
| Class | IoU |
|---|---|
| No Damage | 57.95% |
| Major Damage | 38.62% |
| Destroyed | 38.27% |
| Minor Damage | 7.90% (weakest class) |

## Run locally
    git clone https://github.com/PrashamKothari6124/Post-Disaster-Damage-Assessment.git
    cd Post-Disaster-Damage-Assessment/Web_Application
    python -m venv venv
    venv\Scripts\activate
    pip install -r requirements.txt
    python app.py

Then open http://127.0.0.1:5000.

## Folder structure
- `Model_Training/`: Kaggle notebook, model definition and requirements
- `Web_Application/`: Flask app, trained `siamUnet.pt`, templates and static files

## Team
- Monish
- Prasham Kothari

## Credits
- Siamese U-Net design inspired by [microsoft/building-damage-assessment-cnn-siamese](https://github.com/microsoft/building-damage-assessment-cnn-siamese).