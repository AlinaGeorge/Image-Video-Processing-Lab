# VIDEO DENOISING USING SPATIAL AND TEMPORAL FILTERING

## 1. Introduction
This experiment implements and compares three video denoising techniques: spatial denoising, plain temporal averaging, and motion-compensated temporal averaging. Gaussian noise is added to a 10-second video, and the performance of each method is evaluated using PSNR.

## 2. Methodology

### 2.1 Video Loading and Frame Extraction
A 10-second video was loaded using OpenCV, converted into grayscale frames, and stored for further processing.

### 2.2 Gaussian Noise Addition
Gaussian noise was added to every frame using:

**σ = 10 + (K mod 20)**

where K represents the frame index and σ is the standard deviation of the noise. Random noise values were generated using a normal distribution with zero mean. Pixel values were clipped to the range 0–255.

### 2.3 Spatial Denoising
Each noisy frame was independently denoised using `cv2.fastNlMeansDenoising()`. This method identifies similar image patches within a frame and reduces noise while preserving details.

### 2.4 Plain Temporal Averaging
Each frame was denoised by averaging it with two previous and two subsequent frames, giving a maximum window of five frames. This reduces random noise but may produce blurring or ghosting when objects move.

### 2.5 Motion-Compensated Temporal Averaging
Farneback optical flow was used to estimate pixel movement between the centre frame and neighbouring frames. The neighbouring frames were warped using `cv2.remap()` to align them with the centre frame before averaging, reducing motion-related ghosting.

### 2.6 Performance Evaluation
The denoised frames were compared with their corresponding original frames using Peak Signal-to-Noise Ratio (PSNR).

**PSNR = 10 log₁₀(MAX² / MSE)**

where MAX = 255 for an 8-bit grayscale image and MSE is the Mean Squared Error. A higher PSNR generally indicates better reconstruction quality.

## 3. Results and Observations

The three denoising techniques were compared using PSNR.

| Denoising Method | PSNR (dB) |
|---|---:|
| Spatial Denoising | 32.53 |
| Plain Temporal Averaging | 28.94 |
| Motion-Compensated Averaging | 30.92 |

**Observations:**
- Spatial denoising achieved the highest PSNR of 32.53 dB for the selected frame.
- Plain temporal averaging produced the lowest PSNR due to ghosting and blurring caused by object movement.
- Motion-compensated averaging achieved 30.92 dB, improving the PSNR by 1.98 dB compared with plain temporal averaging.
- Optical flow helped align moving objects and reduce ghosting.

## 4. Conclusion
Spatial denoising achieved the highest PSNR for the selected frame, while motion-compensated averaging performed better than plain temporal averaging. The experiment demonstrates that motion compensation helps reduce ghosting and improves temporal denoising.
