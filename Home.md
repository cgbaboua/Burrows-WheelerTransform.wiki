# Welcome to the Burrows-WheelerTransform wiki!

## Introduction
This wiki aims to explain the workings of the Burrows-Wheeler Transform (BWT) and how to use our tool for string manipulation, mismatch management, and visualization. The implementation is in Python and covers various aspects of BWT processing.

## Burrows-Wheeler Transform
### Basic Principle
- **Description**: BWT is a string transformation technique used in data compression and bioinformatics. It rearranges a regular string into a format that groups similar characters together, facilitating the compression process.
- **How It Works**:
  - **Step 1**: Generate all rotations of the initial string.
  - **Step 2**: Sort these rotations lexicographically.
  - **Step 3**: Extract the last column from the resultant matrix.

### Transformation Example
- **Input String**: `"BANANA"`
- **Adding the character "$" at the end of the string**: `"BANANA$"`
- **Rotations**: 
<img width="61" alt="BWT" src="https://github.com/cgbaboua/Burrows-WheelerTransform/assets/126196848/0666215c-dd5b-426a-bffa-22bc734b4171">

- **Sorting**:
<img width="61" alt="BWT_sorted" src="https://github.com/cgbaboua/Burrows-WheelerTransform/assets/126196848/7d5d72b3-67b4-4dbf-91fa-b3949d3e7c2d">

- **BWT Result**: `"ANNB$AA"`

## Using the BWT.py Script
- **Launching the Script**: 
```python
`python3 python/BWT.py [--string "YourString"] [--pattern "YourPattern"] [--mismatch 0]`
```
- **Arguments** (all optional due to default values provided by the tool):
  - `--string`: The string to process. If not provided, a default string (typically a predefined ATP8 sequence) is used.
  - `--pattern`: The pattern to match in the string. If not provided, a default pattern (such as "AATC") is used. 
  - `--mismatch`: The number of allowed mismatches in pattern matching. Defaults to 1 if not specified.

> Note: The `--string` and `--pattern` arguments are interdependent. If one is provided, the other must also be specified. The `--mismatch` argument can be provided independently.

## Navigating the Interactive Graph

- **Opening the Graph**: The interactive HTML graph is automatically opened in the default web browser.
- **Data Interpretation**:
  * Each line represents a pattern match in the string.
![BWT_plot_BANANA 2](https://github.com/cgbaboua/Burrows-WheelerTransform/assets/126196848/a1dab955-6a07-4f2c-96b0-c322f4943c48)
  * All positions of each match, are indicated in the graph when hovering over any letter of the match

### Interactive Features :
The interactive graph provided by Plotly not only allows for detailed analysis of data points and patterns but also facilitates the management of large sequences with more than 70 characters or residues. Here’s how you can make the most of the graph's features:
  - **Hover Over Details**: Hovering over any letter in the graph displays detailed information about the match positions, providing a comprehensive understanding of the match locations within the string.
<img width="1398" alt="BWT_plot_position" src="https://github.com/cgbaboua/Burrows-WheelerTransform/assets/126196848/88228794-5285-44cd-898f-91a0b3464ae1">

  - **Zoom**: Click and drag to select a specific area of the graph for a detailed view.
  <img src="https://github.com/cgbaboua/Burrows-WheelerTransform/assets/126196848/01a354f9-a1c9-40de-8c05-bc897cb2ca84" width="415" />
<p float="left">
  <img src="https://github.com/cgbaboua/Burrows-WheelerTransform/assets/126196848/c44d298b-29c9-4fe4-8974-b7f0311f8321" width="400" /> 
  <img src="https://github.com/cgbaboua/Burrows-WheelerTransform/assets/126196848/9c4d3b2a-8d8a-4b32-bb37-ac7ae73c8db0" width="400" />
</p>

  - **Download plot as a PNG**: This option allows you to download the current view of the graph as a PNG image file, which can be saved to your device.
<img width="415" alt="Capture d’écran 2023-11-30 à 11 37 20" src="https://github.com/cgbaboua/Burrows-WheelerTransform/assets/126196848/90ce12e8-1175-4481-8985-b9086e0b7525">

  - **Reset Axes**: Click this to reset the graph to its initial view, undoing any zoom or pan actions you have taken.
<img width="415" alt="Capture d’écran 2023-11-30 à 11 37 13" src="https://github.com/cgbaboua/Burrows-WheelerTransform/assets/126196848/d7027dfd-276d-4b7d-8b93-0d6ee1bc41dd">

  - **Autoscale**: This feature automatically adjusts the graph to fit the data points within the current view window.
<img width="415" alt="Capture d’écran 2023-11-30 à 11 37 07" src="https://github.com/cgbaboua/Burrows-WheelerTransform/assets/126196848/c5e12e56-573a-4e4a-a1d0-c3f3cf9b0eca">


  - **Zoom Out**: Use this to decrease the magnification level of the graph, allowing you to see a larger area and more data points.
<img width="415" alt="Capture d’écran 2023-11-30 à 11 37 03" src="https://github.com/cgbaboua/Burrows-WheelerTransform/assets/126196848/b607083f-60a8-4be8-bcb9-024973162014">

  - **Zoom In**: This allows you to increase the magnification level of the graph, focusing on a smaller area in more detail.
<img width="415" alt="Capture d’écran 2023-11-30 à 11 36 57" src="https://github.com/cgbaboua/Burrows-WheelerTransform/assets/126196848/f28449b7-fb1a-40cf-891a-e70aa784ed6a">

  - **Pan**: Click and drag to move the entire graph display area in any direction to view different parts of the data.
<img width="415" alt="Capture d’écran 2023-11-30 à 11 36 51" src="https://github.com/cgbaboua/Burrows-WheelerTransform/assets/126196848/5a5489ae-fbac-482c-867c-fedcafc52dc8">


- **Axis Manipulation**: 
  - The left and right arrow icons allow you to expand or compress the space between data points along the axis.
    ![test](https://github.com/cgbaboua/Burrows-WheelerTransform/assets/126196848/eebf2197-0ce5-4f19-8908-beb27b74ab6c)
  - The double arrow icon enables panning along the axis, useful for navigating through the data sequence.
    ![flechedouble](https://github.com/cgbaboua/Burrows-WheelerTransform/assets/126196848/263610e8-83d0-4f1d-99da-8d905f6d3e0e)


> These features ensure that you can tailor the graph to your specific needs, whether you are looking to get an overview of the entire sequence or delve into a detailed analysis of a particular segment.




## Examples
- Using the string `"BANANA"` with the pattern `"NA"` and 1 mismatches.
    - Run : 
    ```python
    `python3 python/BWT.py --string "BANANA" --pattern "NA" `
    ```
    ![newplot-4](https://github.com/cgbaboua/Burrows-WheelerTransform/assets/126196848/679343f4-4080-4262-b203-a26b63ac855e)

    
- Using the string [`seq.txt`](https://github.com/cgbaboua/Burrows-WheelerTransform/blob/main/examples/seq.txt) file with the pattern `"ATTC"` and 0 mismatch.
    - Run : 
    ```python
    `python3 python/BWT.py --string examples/seq.txt --pattern "ATTC" --mismatch 0 `
    ```
    ![newplot-5](https://github.com/cgbaboua/Burrows-WheelerTransform/assets/126196848/460c780e-c3d8-4f89-84c7-64dc13c2b3fd)




