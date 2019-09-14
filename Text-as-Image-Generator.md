**Purpose** : make the laser draw textual-input (i.e. "Hello World"). 

**Methodology** : 
1. store each `char` (i.e. 'A') and its **sequence of coordinates** in a LUT (dictionary)
2. use LUT to convert input-text into coordinate-sequence from the first-char to the last 
3. write coordinate-sequence to a **text-file** for the electronics to draw