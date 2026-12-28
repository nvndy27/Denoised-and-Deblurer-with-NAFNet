# NAFNet Image Restoration Web App

Web application for image restoration using pretrained NAFNet models.
The application supports two main image restoration tasks:

* **Denoising:** remove noise from noisy smartphone images.
* **Deblurring:** restore blurred images and improve image sharpness.

**Demo (backend API):** [huggingface.co/spaces/Duyy435/NAFNet](https://huggingface.co/spaces/Duyy435/NAFNet)

The system uses a **Flutter Web frontend** and a **Python FastAPI backend**. The backend runs pretrained NAFNet checkpoints to process uploaded images and return restored results to the user.

---

## 1. Project Overview

This project demonstrates an end-to-end AI image restoration pipeline.

The workflow of the system is as follows:

```text
User uploads image
        ↓
Flutter Web sends image to backend
        ↓
Backend loads the selected NAFNet model
        ↓
Backend runs image restoration inference
        ↓
Restored image is returned to frontend
        ↓
Web app displays Before / After result
```

The main goal of this project is to build a practical web demo that allows users to restore degraded images directly through a browser. Instead of only running model inference in a notebook or script, this project integrates the AI model into a complete application with frontend, backend, API communication, and visual result display.

NAFNet is used as the restoration model because it provides strong performance for low-level vision tasks such as image denoising and image deblurring. In this project, pretrained NAFNet checkpoints are used for inference, so the focus is on system integration and application development rather than training the model from scratch.

---

## 2. Main Features

### 2.1. Image Denoising

The denoising feature removes noise from noisy images, especially photos captured in low-light environments or with high ISO settings.

**Model information:**

| Item                             | Description                               |
| -------------------------------- | ----------------------------------------- |
| Task                             | Image Denoising                           |
| Model                            | NAFNet-SIDD                               |
| Checkpoint                       | `nafnet_sidd_width32.pth`                 |
| Dataset used by pretrained model | SIDD — Smartphone Image Denoising Dataset |
| Input                            | Noisy image                               |
| Output                           | Restored image with reduced noise         |
| Reported benchmark               | 40.30 dB PSNR on SIDD                     |

The denoising model is suitable for restoring smartphone images that contain visible noise, grain, or low-light degradation. The backend receives the uploaded image, preprocesses it, runs NAFNet-SIDD inference, and returns the denoised output.

---

### 2.2. Image Deblurring

The deblurring feature restores images affected by motion blur, camera shake, or defocus blur.

**Model information:**

| Item                             | Description                            |
| -------------------------------- | -------------------------------------- |
| Task                             | Image Deblurring                       |
| Model                            | NAFNet-GoPro                           |
| Checkpoint                       | `nafnet_gopro_width64.pth`             |
| Dataset used by pretrained model | GoPro                                  |
| Input                            | Blurry image                           |
| Output                           | Restored image with improved sharpness |
| Reported benchmark               | 33.69 dB PSNR on GoPro                 |

The deblurring model is used to improve the sharpness of blurred images. After the user uploads a blurry image, the backend runs the pretrained NAFNet-GoPro model and returns a clearer restored result.

---

## 3. Model Information

### 3.1. NAFNet

NAFNet stands for **Nonlinear Activation Free Network**. It is an image restoration model introduced in the paper **“Simple Baselines for Image Restoration”**.

Unlike many CNN-based image restoration networks that rely heavily on nonlinear activation functions such as ReLU, GELU, Sigmoid, or Softmax, NAFNet simplifies the network design by removing nonlinear activation functions. Despite this simplified architecture, NAFNet achieves strong performance on image restoration benchmarks.

NAFNet is designed for low-level computer vision tasks, including:

* Image denoising
* Image deblurring
* Image restoration
* Image enhancement

In this project, NAFNet is used as a pretrained inference model. The application does not retrain NAFNet from scratch. Instead, it loads official pretrained checkpoints and uses them to restore user-uploaded images.

---

### 3.2. Model Summary

| Task             | Model        | Checkpoint                 | Dataset | Reported PSNR |
| ---------------- | ------------ | -------------------------- | ------- | ------------- |
| Image Denoising  | NAFNet-SIDD  | `nafnet_sidd_width32.pth`  | SIDD    | 40.30 dB      |
| Image Deblurring | NAFNet-GoPro | `nafnet_gopro_width64.pth` | GoPro   | 33.69 dB      |

> Note: The PSNR values above are reported benchmark results from the original NAFNet paper. This project uses pretrained checkpoints for inference and focuses on building a working web-based image restoration application.

---

## 4. Tech Stack

### 4.1. Frontend

The frontend is built with **Flutter Web**. It provides a simple user interface for uploading images, selecting the restoration task, sending the image to the backend, and displaying the restored result.

**Technologies used:**

* Flutter
* Flutter Web
* Dart
* HTTP multipart request
* Before / After image preview

**Frontend responsibilities:**

* Allow users to upload images from their device.
* Let users choose between denoising and deblurring.
* Send images to the backend through HTTP multipart request.
* Receive restored images from the backend.
* Display the original and restored images for comparison.

---

### 4.2. Backend

The backend is built with **Python FastAPI**. It receives uploaded images from the frontend, loads the corresponding pretrained NAFNet model, performs inference, and returns the restored image.

**Technologies used:**

* Python
* FastAPI
* PyTorch
* Pillow
* OpenCV
* NAFNet pretrained checkpoints

**Backend responsibilities:**

* Receive image files from the Flutter Web frontend.
* Validate and preprocess uploaded images.
* Load the selected NAFNet checkpoint.
* Run image restoration inference.
* Save or encode the restored image.
* Return the restored output to the frontend.

---

### 4.3. AI Model

The AI component uses pretrained NAFNet models for image restoration.

**Models used:**

* NAFNet-SIDD for image denoising
* NAFNet-GoPro for image deblurring

**Official NAFNet repository:**

```text
https://github.com/megvii-research/NAFNet
```

---

## 5. System Architecture

The system consists of three main parts:

```text
Frontend: Flutter Web
    ↓
Backend API: FastAPI
    ↓
AI Inference: PyTorch + NAFNet
```

### 5.1. Frontend Layer

The frontend provides the user interface. Users can upload an image, choose the restoration mode, and view the restored output.

### 5.2. Backend Layer

The backend handles API requests from the frontend. It receives image files, calls the corresponding model inference function, and returns the processed image.

### 5.3. Model Inference Layer

The model inference layer uses PyTorch to load pretrained NAFNet checkpoints. Depending on the selected task, the backend runs either the denoising model or the deblurring model.

---

## 6. Image Restoration Pipeline

The image restoration process includes the following steps:

1. User uploads an image through the Flutter Web interface.
2. The frontend sends the image to the FastAPI backend using multipart request.
3. The backend receives and preprocesses the image.
4. The backend selects the correct pretrained NAFNet model based on the task.
5. The model performs image restoration inference.
6. The restored image is converted into a format suitable for response.
7. The backend returns the restored image to the frontend.
8. The frontend displays both the original image and the restored image.

---

## 7. Project Contribution

This project focuses on building a complete AI-powered image restoration web application.

Main contributions:

* Built a Flutter Web frontend for image upload and before/after result preview.
* Implemented HTTP multipart communication between frontend and backend.
* Developed a FastAPI backend for receiving images and returning restored outputs.
* Integrated pretrained NAFNet checkpoints for denoising and deblurring.
* Designed an end-to-end image restoration pipeline from user upload to restored image display.
* Organized the system into frontend, backend, and model inference components.

---

## 8. Why NAFNet?

NAFNet was selected for this project because:

* It supports both image denoising and image deblurring tasks.
* It provides pretrained checkpoints for common image restoration datasets.
* It achieves strong benchmark performance on SIDD and GoPro datasets.
* It has a relatively simple yet effective architecture.
* It is suitable for building a practical demo application for image restoration.

Compared with traditional image processing methods, deep learning-based restoration models such as NAFNet can learn more complex image degradation patterns and produce better visual results in many real-world cases.

---

## 9. Results

The application successfully demonstrates an end-to-end image restoration workflow.

Users can:

* Upload a noisy or blurry image.
* Choose denoising or deblurring mode.
* Send the image to the backend.
* Receive a restored image generated by NAFNet.
* Compare the original and restored images using the before/after preview.
* See measured statistics such as processing time and sharpness (variance of the Laplacian) before and after.

The app does not show a quality score. PSNR and SSIM need a clean reference image, which user uploads do not have.

The project shows how a pretrained image restoration model can be integrated into a web application and used as a practical AI service.

---

## 10. Limitations

Although the system works as a practical demo, it still has some limitations:

* The model inference speed depends on the hardware running the backend.
* Large images may require more processing time and memory.
* The system uses pretrained checkpoints and does not retrain or fine-tune the model on custom data.
* The restoration result may vary depending on image quality, noise level, blur type, and input resolution.
* The current version focuses on image restoration inference rather than large-scale deployment optimization.

---

## 11. Future Improvements

Possible improvements for the project include:

* Add GPU support for faster inference.
* Improve backend performance for large image inputs.
* Add progress indicators during image processing.
* Support batch image restoration.
* Add image download functionality after restoration.
* Deploy the backend to a cloud platform.
* Add more restoration tasks such as low-light enhancement or super-resolution.
* Evaluate restored images using PSNR, SSIM, or perceptual quality metrics on a custom test set.

---

## 12. Repository

```text
https://github.com/nvndy27/Denoised-and-Deblurer-with-NAFNet
```
