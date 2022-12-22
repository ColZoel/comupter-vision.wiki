###### *Under Construction* 
---

# Introduction

Optical Computer Recognition (OCR) is a subset of computer vision in which, in simple terms, a computer algorithm is trained to identify text in an image. For the sake of clarity, I will use OCR to describe models that read type-text and handwriting recognition (HWR) to describe similar models that read handwriting. Although this is a convention, you may come across papers, programs, and packages that do not make that distinction. 

Many large tech firms have models that have been pre-trained on very large datasets of text and are considered the standard in the industry. Such as AWS, Meta, Apple, Adobe, and Google. Your experience with any of these OCRs will likely be similar, but I will focus on applications of Google's [Tesseract OCR](https://github.com/tesseract-ocr/tesseract). 

Tesseract is available (or there are wrappers available) in a variety of languages; for demonstration, I will use Python which tends to be most popular among experienced and novice developers. 

# Installing Tesseract
For installation instructions for your specific system, visit [Tesseract's documentation](https://tesseract-ocr.github.io/tessdoc/Installation.html). 

## MacOS

If you want to use Tesseract on your Mac, a normal pip install will not work. You will need to install it via [Homebrew](https://brew.sh), which is a MacOS-specific supplementary package manager.

To install Hombrew: 
`$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

Once homebrew is installed, use one of the following codes, depending on if you use Apple Silicon (M-series chips) or Intel/AMD.

If your computer has Apple Silicon:
`$ arch -arm64 brew install Tesseract`

otherwise:
`$ brew install Tesseract`

## Google Colab
If you use a Colab environment, the most recent Tesseract is already installed. You may need to update to a different version depending on what you want to do (for example, see NLP). 

# Creating the project

## wrappers

### Pytesseract
In python, we often use the [Pytesseract](https://pypi.org/project/pytesseract/) wrapper to access Tesseract. This is a wrapper for the Tesseract CLI, which becomes inefficient for large datasets because the model is loaded upon every call. It is otherwise very user-friendly and effective.

There are options to thread (read several images at the same time) with Pytesseract that can boost optimality.

### Tesserocr
If speed is an issue or you would like to access word or character attributes such as boldness, letter case (e.g., uppercase or lowercase letters) or identify the font type, you should use [Tesserocr](https://github.com/sirfz/tesserocr). This wrapper wraps to C++ and only loads the model once. Threading is also available. 

Unlike Pytesseract, most of the preprocessing such as skew adjustment and line recognition is done in-house, resulting in less written code for you. 

#### Install

In Colab, you can import Pytesserect like normal, but there is a bit of a process to import Tesserocr. 

    $ !apt-get install tesseract-ocr libtesseract-dev libleptonica-dev  pkg-config --quiet
    $ !pip install tesserocr --quiet
    $ import tesserocr

The ``--quiet`` option is only to prevent the console from printing every dependency it downloads (it just makes things look nicer). 

## preprocessing

Like most computer vision projects, you will need to perform some kind of preprocessing prior to passing an image through an OCR. There are many ways to do this, but one of the easiest and most efficient packages is [OpenCV](https://opencv.org/). 

To install:

On MacOS ``$ brew install opencv``
or (in general) `` $ pip install opencv-python``



I have a [Colab tutorial](https://colab.research.google.com/drive/161l8peGbFeoFrGQazRXpG9pU-4tPiGCs?usp=sharing) prepared for how to use OpenCV for preprocessing. The notebook and Python files are available in this [repository](https://github.com/ColZoel/comupter-vision). 

# Implementation

## Tesserocr
Tesserocr has plenty of functionality. I will show here how to return text from an image and identify certain characteristics of that text, such as its case (e.g., uppercase or lowercase), whether it is bolded, and identify the font type. 

### Read Text
There are two ways to read text: use ``PyTessBaseAPI`` in a ``with`` function or the ``.getstring()`` attribute. 

    from tesserocr import PyTessBaseAPI
    with PyTessBaseAPI() as api:    # with loop will close the API automatically after all images have been read
        api.SetImageFile(img)
        print(api.GetUTF8Text())  # actual text reading
        print(api.AllWordConfidences()) # returns a grid of % confidence for the accuracy of each word
    


