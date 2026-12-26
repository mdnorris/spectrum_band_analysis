# Spectrum Band Analysis

Detects which radio channels are occupied by treating a spectrogram as an image and applying computer vision thresholding.

![Spectrogram with bright vertical bands where channels are in use](spectrogram_preview.png)

The spectrogram from the notebook. Frequency runs left to right and time runs top to bottom. Bright vertical bands are stronger signals.

## How it works

1. Load the spectrogram (`.tif`) with OpenCV and shift its values to start at zero.
2. Try thresholds from 70 to 119. Keep the one that best separates the average signal of occupied and unoccupied channels.
3. Map each channel's start and end frequency to image columns, and total the thresholded pixels at the channel's edges.
4. Label a channel as occupied when its total falls below a cutoff.

## Result

The method labels **82%** of channels correctly. The threshold was tuned on the same labeled channels used for scoring, so this is an in-sample figure and not an estimate of performance on new data.

## Running it

Open `spectrum_analysis_2.ipynb` (written for Python 3.7). It needs two input files that are not included: `spectrogram.tif` and `channel-metadata.csv`, which has the columns `start_frequency`, `end_frequency` and `occupied`.

```bash
pip install numpy pandas matplotlib opencv-python jupyter
```

**Stack:** Python, OpenCV, NumPy, pandas
