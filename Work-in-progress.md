This is a side project I've been working litle by litle for a few years...  
  
The final goal is to build an application that plays Set game (https://en.wikipedia.org/wiki/Set_(card_game): the input is a photo of a board of 12 (or more) cards like this one:  
<img src="https://user-images.githubusercontent.com/8144090/98802392-8d633600-2413-11eb-96a3-14331dae4dd6.jpg" width=400> 


And the output is the identification of a "set" of three cards (or all the possible sets in this board) according to the rules of the game:  
<img src="https://user-images.githubusercontent.com/8144090/98802503-b5529980-2413-11eb-887b-626108971137.jpg" width=400>

The hardest part is the image recognition task: segment and label the cards. Then, finding the sets it's easy with brute force since the number of possible sets is not high.  

## Card segmentation

## Training a image classifier to label a single card.
### Building a training set
I manually label the images by storing the labels in the filename, after the original filename separated by a dash `-` (to keep track of the source file).   
I adopted the following conventions to code the 4 attributes x 3 values: the filename consists of 4 letters describing the attributes in the following order:
1. color: 
    * `r`: red
    * `g`: green
    * `p`: purple
2. number: `1`, `2`, `3`
3. shape:
    * `d`: diamond
    * `s`: squiggle
    * `o`: oval
4. shading:
    * `s`: solid
    * `t`: striped
    * `o`: open

For example image `IMG_20170518_204728_0-g1oo.jpg`is labeled: (green, 1, oval, open):  
<img src="https://user-images.githubusercontent.com/8144090/98828574-869aea00-2438-11eb-861a-0946ac64fa9d.png" width=200>

### Training the classifier


