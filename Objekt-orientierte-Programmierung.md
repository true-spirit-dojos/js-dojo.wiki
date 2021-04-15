# Übungen

* [Canvas Exercise](https://stackblitz.com/edit/exercise-canvas)
🇬🇧 implement classes `Rectangle` and `Circle` by extending `Shape` and with suitable `makePath` method
  - **Rectangle**
    - constructor takes params: (x, y, width, height), where x,y are the coordinates of the top-left corner
    - `makePath` can be implemented with `this.context` and: https://www.w3schools.com/tags/canvas_rect.asp
    - ⚠️ note that `begin/closePath()` on the context is already called in `Shape.draw`
  - **Circle**
    - constructor takes params: (x, y, radius), where x,y are the coordinates of the center
    - `makePath` can be implemented with this.context and: https://www.w3schools.com/tags/canvas_arc.asp 
