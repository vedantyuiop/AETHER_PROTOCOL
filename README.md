# AETHER PROTOCOL

An air invaders game controlled by hand gestures through your webcam, built with Python.

## Requirements
- Python 3.12
- A webcam

## How to run
```
git clone https://github.com/vedantyuiop/AETHER_PROTOCOL.git
cd AETHER_PROTOCOL
pip install -r requirements.txt
python air_invaders_aether_competition.py
```

## Training your own gestures (optional)
Run these in order:

1. `python 01_collect_dataset.py` to record gesture samples
2. `python 03_train_gesture_model.py` to train the model
3. `python 04_test_live_gestures.py` to test it live

## Project files
| File | Purpose |
|---|---|
| `air_invaders_aether_competition.py` | Main game |
| `02_normalisation_demo.py` | Demo of data normalisation |
| `config.py` | Settings |
| `features.py` | Gesture feature extraction |
| `vision_utils.py` | Camera and vision helpers |
| `gesture_model.pkl` | Trained gesture model |
| `gestures.csv` | Gesture dataset |
| `models/hand_landmarker.task` | Hand tracking model |

## Author
Vedant Bandral