# Ex05 Image Carousel
## Date : S10/12/2026
## NAME : YUVARAJ M
##  REG NO : 212224040377

## AIM
To create a Image Carousel using React 

## ALGORITHM
### STEP 1 Initial Setup:
Input: A list of images to display in the carousel.

Output: A component displaying the images with navigation controls (e.g., next/previous buttons).

### Step 2 State Management:
Use a state variable (currentIndex) to track the index of the current image displayed.

The carousel starts with the first image, so initialize currentIndex to 0.

### Step 3 Navigation Controls:
Next Image: When the "Next" button is clicked, increment currentIndex.

If currentIndex is at the end of the image list (last image), loop back to the first image using modulo:
currentIndex = (currentIndex + 1) % images.length;

Previous Image: When the "Previous" button is clicked, decrement currentIndex.

If currentIndex is at the beginning (first image), loop back to the last image:
currentIndex = (currentIndex - 1 + images.length) % images.length;

### Step 4 Displaying the Image:
The currentIndex determines which image is displayed.

Using the currentIndex, display the corresponding image from the images list.

### Step 5 Auto-Rotation:
Set an interval to automatically change the image after a set amount of time (e.g., 3 seconds).

Use setInterval to call the nextImage() function at regular intervals.

Clean up the interval when the component unmounts using clearInterval to prevent memory leaks.

## PROGRAM
Carosel.js
```

import React, { useState, useEffect } from 'react';
import './Carousel.css';

function Carousel() {
  const images = [
    '/beach.jpeg',
    '/mountain.jpeg',
    '/forest.jpeg'
  ];

  const [currentIndex, setCurrentIndex] = useState(0);

  const nextImage = () => {
    setCurrentIndex((currentIndex + 1) % images.length);
  };

  const previousImage = () => {
    setCurrentIndex(
      (currentIndex - 1 + images.length) % images.length
    );
  };

  useEffect(() => {
    const timer = setInterval(() => {
      setCurrentIndex(index => (index + 1) % images.length);
    }, 3000);

    return () => clearInterval(timer);
  }, [images.length]);

  return (
    <div className="carousel">
      <h2>Image Carousel</h2>

      <img
        src={images[currentIndex]}
        alt="Carousel"
      />

      <br />

      <button onClick={previousImage}>Previous</button>
      <button onClick={nextImage}>Next</button>
    </div>
  );
}

export default Carousel;

```
Carosel.css
```

.carousel {
  text-align: center;
  margin: 50px auto;
}

.carousel img {
  width: 400px;
  height: 250px;
  object-fit: cover;
  border-radius: 10px;
}

button {
  margin: 10px;
  padding: 10px 20px;
  background: blue;
  color: white;
  border: none;
  cursor: pointer;
  border-radius: 5px;
}

button:hover {
  background: darkblue;
}

```
App.cs
```

import React from 'react';
import Carousel from './Carousel';

function App() {
  return (
    <div>
      <Carousel />
    </div>
  );
}

export default App;

```


## OUTPUT
![alt text](image.png)
![alt text](image-1.png)

## RESULT
The program for creating Image Carousel using React is executed successfully.