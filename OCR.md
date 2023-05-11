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

Unlike Pytesseract, most of the preprocessing such as skew adjustment and line recognition are done in-house, resulting in less written code for you. 

#### Install

In Colab, you can import Pytesserect like normal, but there is an extra step to import Tesserocr. 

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

Note that Tesserocr works well with [Pillow](https://pillow.readthedocs.io/en/stable/handbook/overview.html), but cannot read OpenCV images. 
IF you plan to use OpenCV for advanced image processing, there is a workaround. 
     
    from PIL import Image
    pil_image = cv2.cvtColor(cv2_image, cv2.COLOR_BGR2RGB)
    pil_image = Image.fromarray(pil_image)

Notice that we change the color mapping before creating a Pillow image from the image array. 

### Load Restricted Lexicon

_The following code snippets include a `with` statement. This is helpful if you are looping over images or levels (explained below) to keep Tesseract in memory instead of loading the model upon each call. It is not necessary._

If you have a specific set of characters you want to look for with Tesseract, you can set a whitelist of acceptable text. This removes the possibility that Tesseract would predict uncommon punctuation or other characters that you are certain are not contained in the document, thus returning more accurate text recognition. 

To do this:
     
    from tesserocr import PyTessBaseAPI
     with PyTessBaseAPI() as api:
        api.SetVariable("tessedit_char_whitelist", open("path_to_whitelist.txt").read().strip())

in this case, whitelist.txt could include the following: 


ABCDEFGHIJKLMNOPQRSTUVWXYZ
abcdefghijklmnopqrstuvwxyz
0123456789


which means Tesseract will not return punctuation or any other non-alphanumeric character (including accented characters). You can specify the punctuation you want to keep by simply putting it in the .txt file. If you don't include a whitelist, tesseract defaults to include all punctuation, accents, and alpha-numeric characters in the loaded language (for Latin-scripted languages like English and Spanish). 

### Read Text

#### API
There are a few ways to read text: use ``PyTessBaseAPI`` in a ``with`` function, the ``.image_to_string()`` or ``file_to_string`` attributes. 

    from tesserocr import PyTessBaseAPI
    with PyTessBaseAPI() as api:    # with loop will close the API automatically after all images have been read
        api.SetImageFile(img)
        api.GetUTF8Text()  # actual text reading
        print(api.AllWordConfidences()) # returns a grid of % confidence for the accuracy of each word
    
True, you don't have to use a ``with`` function, but then you would need to explicitly close the OCR reader when you are done using it by calling ``api.End()``. 

### custom segmentation modes

you can specify which type of page segmentation you want to employ in Tesseract. By default, Tesserocr uses PSM_AUTO. 


|int value| Page segmentation modes| Attribute Equivalent| 
|---|---|---|
| 0 | Orientation and script detection (OSD) only. | OSD_ONLY = PSM_OSD_ONLY
| 1 | Automatic page segmentation with OSD. | AUTO_OSD = PSM_AUTO_OSD
| 2 | Automatic page segmentation, but no OSD, or OCR. | AUTO_ONLY = PSM_AUTO_ONLY
| 3 | Fully automatic page segmentation, but no OSD. (Default) | AUTO = PSM_AUTO
| 4 | Assume a single column of text of variable sizes. | SINGLE_COLUMN = PSM_SINGLE_COLUMN
| 5 | Assume a single uniform block of vertically aligned text. | SINGLE_BLOCK_VERT_TEXT = PSM_SINGLE_BLOCK_VERT_TEXT
| 6 | Assume a single uniform block of text. | SINGLE_BLOCK = PSM_SINGLE_BLOCK
| 7 | Treat the image as a single text line. |  SINGLE_LINE = PSM_SINGLE_LINE
| 8 | Treat the image as a single word. | SINGLE_WORD = PSM_SINGLE_WORD
| 9 | Treat the image as a single word in a circle. | CIRCLE_WORD = PSM_CIRCLE_WORD
| 10| Treat the image as a single character. | SINGLE_CHAR = PSM_SINGLE_CHAR
| 11| Sparse text. Find as much text as possible in no particular order. | SPARSE_TEXT = PSM_SPARSE_TEXT
| 12| Sparse text with OSD. | SPARSE_TEXT_OSD = PSM_SPARSE_TEXT_OSD
| 13| Raw line. Treat the image as a single text line, bypassing hacks that are Tesseract-specific. | RAW_LINE = PSM_RAW_LINE


You implement this when calling `PyTessBaseAPI()` for example, `PyTessBaseAPI(psm=1)`. The default is `PyTessBaseAPI(psm=3)`.

#### image_to_string

    from PIL import Image
    image = Image.open('sample.jpg')
    print(tesserocr.image_to_text(image))  # print OCR text from image
    # or
    print(tesserocr.file_to_text('sample.jpg'))

This method can be used to thread images using multiple CPU cores. See the [docs] (https://tesseract-ocr.github.io/tessdoc/FAQ#can-i-increase-speed-of-ocr). 

### Interal OCR Levels
Tesserocr is able to access many internal aspects of Tesseract that you may not be able to (easily) view with Pytesseract. One such element that is extremely useful is the iterator over various levels in the OCR. 

To access: 
    from tesserocr import PyTessBaseAPI, RIL, iterate_level
        with PyTessBaseAPI() as api:
            api.SetImageFile(img)
            api.Recognize()  # similar to GetUTF8Text() but doesn't require a specific encoding.
            ri = api.GetIterator()  # <-- iterator
            
            level = RIL.SYMBOL  # OCR level
            for r in iterate_level(ri, level):
                symbol = r.GetUTF8Text(level)  
                conf = r.Confidence(level)`


``RIL.SYMBOL`` accesses each character. The other layers you can choose are:

- BLOCK: (of text/image/separator line)
- PARA: (within a block)
- TEXTLINE (within a paragraph)
- WORD (within a textline)

These are the various chunks of the image that Tesseract will recognize and you can even loop inside each level for a smaller level via a nested loop 

    from tesserocr import PyTessBaseAPI, RIL, iterate_level
    with PyTessBaseAPI() as api:
        api.SetImageFile(img)
        api.Recognize()  # similar to GetUTF8Text() but doesn't require a specific encoding. 
        ri = api.GetIterator()  ` # <-- iterator
        level1 = RIL.BLOCK  # OCR level 
        level2 = RIL.TEXTLINE 
        
        for r in iterate_level(ri, level1):
            block = r.GetUTF8Text(level1)  
            conf = r.Confidence(level1)
            for b in iterate_level(ri, level2):
               line = b.GetUTF8Text(level2)
                conf = r.Confidence(level2)

#### BLOCK OBJECTS
There are a few useful functions for blocks. 

    for b in iterate_level(ri, RIL.BLOCK):
        block_type = ri.BlockType()
        block_box = b.BoundingBoxInternal(RIL.BLOCK)

Here, ri.BlockType() returns the category of the recognized object and b.BoundingBoxInternal(RIL.BLOCK) returns the a tuple of x,y,w,h of the bounding box, e.g. the coordinates of the top left corner and the width and height of the box.  

Here is a list of categories that can be recognized and returned by BlockType():

|int value| block type (source: Tesseract)| Attribute Equivalent| 
|---|---|---|
| 0 | Type is not yet known. Keep as the first element. | PT.UNKNOWN | 
| 1 | Text that lives inside a column. | PT.FLOWING_TEXT| 
| 2 | Text that spans more than one column. | PT.HEADING_TEXT | 
| 3 | Text that is in a cross-column pull-out region. | PT.PULLOUT_TEXT | 
| 4 | Partition belonging to an equation region. | PT.EQUATION | 
| 5 | Partition has inline equation. | PT.INLINE_EQUATION | 
| 6 | Partition belonging to a table region. | PT.TABLE | 
| 7 | Text-line runs vertically. | PT.VERTICAL_TEXT | 
| 8 | Text that belongs to an image. | PT.CAPTION_TEXT | 
| 9 | Image that lives inside a column. | PT.FLOWING_IMAGE | 
| 10 | Image that spans more than one column. | PT.HEADING_IMAGE | 
| 11 | Image that is in a cross-column pull-out region.| PT.PULLOUT_IMAGE | 
| 12 | Horizontal Line.| PT.HORZ_LINE | 
| 13 | Vertical Line.| PT.VERT_LINE | 
| 14 | Lies outside of any column.| PT.NOISE | 
| 15 | Count.| PT.COUNT | 

### Using WordFontAttributes
_Deprecated for Versions after Tesseract 3_

In Tesserocr, WordFontAttributes denote the various "layers" within the text which include words and characters. You have to explicitily access these layers: 
    
    from tesserocr import PyTessBaseAPI, RIL, iterate_level
    with PyTessBaseAPI() as api:
        api.SetImageFile(img)
        api.Recognize()  # similar to GetUTF8Text() but doesn't require a specific encoding. 
        ri = api.GetIterator()  
        level = RIL.SYMBOL  # Symbol is the character, there are other levels you can access 
        for r in iterate_level(ri, level):
            symbol = r.GetUTF8Text(level)  
            conf = r.Confidence(level)
            word_attributes = r.WordFontAttributes()

Here, ``word_attributes`` is a dictionary of all of the font attributes, including: 

- Font_name (str)
- bold (bool) (for Tesseract versions < 4.0)
- italic (bool)
- underlined (bool)
- monospace (bool)
- serif (bool)
- smallcaps (bool)
- pointsize (int)
- font_id (int) (Tesseract id for font)

You access these elements just like any dictionary. For example ``print(word_attributes['bold'])``



There is plenty more that Tesserocr does well such as returning the text's laguagen, layout information, bounding boxes, word boxes, following columns, etc. It is worth taking a look at the [docstrings](https://github.com/sirfz/tesserocr/blob/master/tesserocr.pyx). 

Once you have the text returned, then what? Depending on your goal with the data, you will likely want to perform some postprocessing with NLP. 

Go to next Page --->