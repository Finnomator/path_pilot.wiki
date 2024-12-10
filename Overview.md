# Overview

This section provides an overview of the features and capabilities of **Path Pilot**.

---

## Instructions

Easily preview and edit drive instructions with Path Pilot.

### Welcome Screen

<p align="center">
    <img src="https://github.com/user-attachments/assets/13efc909-aaee-4fc7-9d61-b76533f65480" height="300">
</p>

- **Open**: Load a `.robi_script.json` or `.json` file for editing or previewing.  
- **New**: Create a new `.robi_script.json` file.

The selected file will open in the specified view mode.

---

### View Modes

Select a view mode using the dropdown menu at the top-right corner of the interface. The available view modes are:

#### **Editor**

Directly edit the path your Robi will drive.  
[Learn more](url)

<p align="center">
    <img src="https://github.com/user-attachments/assets/28aef7a9-f64a-499f-802a-07a19957cb73" height="300">
</p>

#### **Visualizer**

Preview the path before sending it to Robi.  
[Learn more](url)

<p align="center">
    <img src="https://github.com/user-attachments/assets/0a8e3ced-cd22-4a50-b9c7-ca6c51dae69e" height="300">
</p>

#### **Split View** (Recommended for Desktop)

View edits and their visualization side by side without switching modes.

<p align="center">
    <img src="https://github.com/user-attachments/assets/67490644-88cc-4c88-8059-e03d805cd6f3" height="300">
</p>

---

## IR Readings

Analyze Robi’s performance and sensor data.

<p align="center">
    <img src="https://github.com/user-attachments/assets/ef092101-d851-4cf4-aca9-300b2064a115" height="300">
</p>

Switch from the instructions editor to the IR readings editor by opening the navigation drawer (top-left) and selecting **IR Readings**.

- **Import IR Reading**: Load a `.bin` file from your Robi to view its IR data.

---

### Edit Your View

Visualize IR readings as black and white dots, representing sensor measurements at specific positions.

<p align="center">
    <img src="https://github.com/user-attachments/assets/87e2d90b-8b92-42db-b81a-06afe8ab778b" height="300">
</p>

#### **Visibility Settings**

Adjust the threshold slider (range: 0–1024) to filter IR readings:
- **0**: Pure black.
- **1024**: Pure white.  

Readings above the threshold will be hidden.

---

#### **Path Approximation Settings**

Enable **IR Path Approximation** in the visibility menu (bottom-left, eye icon) to calculate and display the approximated path (blue line). This tool reconstructs the black line that a line-following robot is designed to follow, such as [[this example](https://projecthub.arduino.cc/lightthedreams/line-following-robot-34b1d3)](https://projecthub.arduino.cc/lightthedreams/line-following-robot-34b1d3).

<p align="center">
    <img src="https://github.com/user-attachments/assets/54add745-a1b3-45bb-bcf3-33996d558657" height="300">
</p>

- **Ramer-Douglas-Peucker Tolerance**: Adjusts the sensitivity of the path to directional changes.  
- **IR Inclusion Threshold**: Controls which black level readings are included in the path calculation, similar to the visibility threshold.
