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
<img width="61" alt="BWT" src="https://drive.google.com/uc?export=download&id=1_nyD_TvsB1YlDI0M5uhnFdopVfsYbpw8">

- **Sorting**:
<img width="61" alt="BWT_sorted" src="https://drive.google.com/uc?export=download&id=1pZl1ygltNInOEJqh5I6IhSjsw4RSM1Dd">

- **BWT Result**: `"ANNB$AA"`

## Using the BWT.py Script
- **Launching the Script**: 
```python
python3 python/BWT.py [--string "YourString"] [--pattern "YourPattern"] [--mismatch 0]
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
  ![BWT_plot_BANANA 2](https://drive.google.com/uc?export=download&id=1SDfQ2WY2cTv92NrzwB85hyO1dpCvoZ0w)

  * All positions of each match, are indicated in the graph when hovering over any letter of the match

### Interactive Features 
The interactive graph provided by Plotly not only allows for detailed analysis of data points and patterns but also facilitates the management of large sequences with more than 70 characters or residues. Here’s how you can make the most of the graph's features:
  - **Hover Over Details**: Hovering over any letter in the graph displays detailed information about the match positions, providing a comprehensive understanding of the match locations within the string.
<img width="1398" alt="BWT_plot_position" src="https://drive.google.com/uc?export=download&id=1JIOovqio3kaEGiNJkIjBfaTYlRE_8rjK">

  - **Zoom**: Click and drag to select a specific area of the graph for a detailed view.
  <img src="https://drive.google.com/uc?export=download&id=1S42-h4cBi9BnnA58chzAmDnlnFQ9Ydj1" width="415" />
<p float="left">
  <img src="https://drive.google.com/uc?export=download&id=1mbb0o5s_XS092WrxDF8vtBgkaUYv11Bq" width="400" /> 
  <img src="https://drive.google.com/uc?export=download&id=1IKWS8fkubRkkRyDoQfeQoxuFT51LPRgm" width="400" />
</p>

  - **Download plot as a PNG**: This option allows you to download the current view of the graph as a PNG image file, which can be saved to your device.
<img width="415" alt="Capture d’écran 2023-11-30 à 11 37 20" src="https://drive.google.com/uc?export=download&id=1gfP7DdZnkdIJn9Co77d2Ka01GT2tLhk9">

  - **Reset Axes**: Click this to reset the graph to its initial view, undoing any zoom or pan actions you have taken.
<img width="415" alt="Capture d’écran 2023-11-30 à 11 37 13" src="https://drive.google.com/uc?export=download&id=1-5vvP0QWRCNZugU1srPopb8Z7WXS1VR2">

  - **Autoscale**: This feature automatically adjusts the graph to fit the data points within the current view window.
<img width="415" alt="Capture d’écran 2023-11-30 à 11 37 07" src="https://drive.google.com/uc?export=download&id=1MDSFctHdtEkuuAf9EvUsruJ21JAVRsT7">


  - **Zoom Out**: Use this to decrease the magnification level of the graph, allowing you to see a larger area and more data points.
<img width="415" alt="Capture d’écran 2023-11-30 à 11 37 03" src="https://drive.google.com/uc?export=download&id=1jiberoHxakToUwWIe70QXvoE134lzI3G">

  - **Zoom In**: This allows you to increase the magnification level of the graph, focusing on a smaller area in more detail.
<img width="415" alt="Capture d’écran 2023-11-30 à 11 36 57" src="https://drive.google.com/uc?export=download&id=1-iCLDvzzFBL1z5nZ_JLXR2mQXYSBRfTE">

  - **Pan**: Click and drag to move the entire graph display area in any direction to view different parts of the data.
<img width="415" alt="Capture d’écran 2023-11-30 à 11 36 51" src="https://drive.google.com/uc?export=download&id=1pam1nvO1e9PZ8sMMod2dwjaM9dHFI7S9">


- **Axis Manipulation**: 
  - The left and right arrow icons allow you to expand or compress the space between data points along the axis.
    ![test](https://drive.google.com/uc?export=download&id=1kKEnLRTJ9jn4cDQl5rHaO5b2sK5IcOhV)
  - The double arrow icon enables panning along the axis, useful for navigating through the data sequence.
    ![flechedouble](https://drive.google.com/uc?export=download&id=1FUv5AFOLCCr_okJMKEFCiq0jzWRigbgm)


> These features ensure that you can tailor the graph to your specific needs, whether you are looking to get an overview of the entire sequence or delve into a detailed analysis of a particular segment.




## Examples
- Using the string `"BANANA"` with the pattern `"NA"` and 1 mismatches.
    - Run : 
    ```python
    python3 python/BWT.py --string "BANANA" --pattern "NA"
    ```

    ![newplot-4](https://drive.google.com/uc?export=download&id=1f-gUWclc54gjQDKbXe_f_Zsi--keshyg)

    
- Using the string [`seq.txt`](https://github.com/cgbaboua/Burrows-WheelerTransform/blob/main/examples/seq.txt) file with the pattern `"ATTC"` and 0 mismatch.
    - Run : 
    ```python
    python3 python/BWT.py --string examples/seq.txt --pattern "ATTC" --mismatch 0 
    ```

    ![newplot-5](https://drive.google.com/uc?export=download&id=1TjqDn54TwUGdPRd5YpJNf72Op9--bFQ1)




