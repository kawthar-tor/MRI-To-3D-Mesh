# MRI to 3D Reconstruction

## Description
This project converts a series of 2D MRI/DICOM slices into a 3D surface mesh.  
It reconstructs volumetric medical imaging data and extracts a 3D model that can be used for visualization, analysis, or 3D printing.

The project is intended for educational and research purposes.

---

## Features
- Load and process MRI/DICOM slices
- Sort slices based on spatial metadata
- Reconstruct a 3D volume from 2D images
- Generate a 3D surface mesh
- Export the mesh to a standard 3D format

---

## File Description

### MRI_To_MESH.py
Main script of this project.
- Loads sorted DICOM/MRI slices
- Stacks slices into a 3D volume
- Applies thresholding or masking
- Extracts a 3D surface mesh
- Saves the resulting mesh file

### MRI_Slices_Sorter.py
Utility script for data preparation.
- Reads DICOM metadata
- Sorts MRI slices in the correct spatial order
- Ensures proper slice stacking for 3D reconstruction

---

## Requirements
- Python 3.x
- NumPy
- pydicom
- scikit-image
- matplotlib 

Install dependencies:
pip install numpy pydicom scikit-image matplotlib

---
## Future Improvements
- Add automatic organ/tumor segmentation
- Support NIfTI format
- Improve mesh smoothing
- Add visualization interface