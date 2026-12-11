# Ex08 Event Registration Web Application
## Date:11-12-2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
~~~
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>CELZANA Cultural Registration</title>
<style>
  body { margin: 0; padding: 30px; background: #eceff1; font-family: Arial, sans-serif; color: #1f2933; }
  .screens { display: flex; flex-wrap: wrap; gap: 40px; justify-content: center; }
  /* Same phone size for every screen */
  .phone { width: 390px; height: 844px; box-sizing: border-box; background: #fff;
           padding: 36px 28px 40px; display: flex; flex-direction: column; align-items: center; }
  .logo { width: 230px; height: 76px; background: #e0f2f1; border: 2px dashed #00796b; color: #00695c;
          display: flex; align-items: center; justify-content: center; font-size: 14px; }
  h1 { margin: 40px 0 0; font-size: 24px; text-align: center; letter-spacing: 1px; }
  .spacer { flex: 1; }
  /* Buttons and colors */
  button { border: 0; color: #fff; font-size: 18px; cursor: pointer; width: 220px; height: 52px; }
  .teal { background: #00796b; } .pink { background: #c2185b; } .purple { background: #6a1b9a; }
  .blue { background: #1565c0; } .cyan { background: #00838f; } .dark { background: #1f2933; }
  /* Screen 1 */
  .icon { margin-top: 48px; width: 170px; height: 170px; border-radius: 50%; background: #fce4ec;
          display: flex; align-items: center; justify-content: center; }
  /* Screen 2 */
  .list { margin-top: 36px; width: 100%; display: flex; flex-direction: column; gap: 20px; }
  .row { display: flex; align-items: center; gap: 16px; }
  .row input { width: 26px; height: 26px; margin: 0; accent-color: #1f2933; }
  .row label { flex: 1; height: 56px; display: flex; align-items: center; justify-content: center;
               color: #fff; font-size: 17px; cursor: pointer; }
  /* Screen 3 */
  form { width: 100%; flex: 1; display: flex; flex-direction: column; align-items: center; }
  .field { width: 100%; }
  .field label { display: block; font-size: 15px; color: #00695c; margin-bottom: 6px; }
  .field input { width: 100%; height: 44px; box-sizing: border-box; border: 0; background: #e0e0e0;
                 padding: 0 12px; font-size: 16px; margin-bottom: 14px; }
</style>
</head>
<body>
<div class="screens">

  <!-- SCREEN 1: WELCOME -->
  <div class="phone">
    <div class="logo"><img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-12-10 205712.png" alt="College logo" style="max-width:100%; max-height:100%"></div>
    <h1 style="margin-top: 56px">CELZANA<br>CULTURAL EVENTS</h1>
    <div class="icon">
      <svg width="100" height="100" viewBox="0 0 24 24" fill="none" stroke="#c2185b" stroke-width="1.8"
           stroke-linecap="round" stroke-linejoin="round" role="img" aria-label="Music note">
        <path d="M9 18V5l12-2v13"/><circle cx="6" cy="18" r="3"/><circle cx="18" cy="16" r="3"/>
      </svg>
    </div>
    <div class="spacer"></div>
    <button class="teal">LOGIN</button>
    <button class="purple" style="margin-top: 16px">REGISTER</button>
  </div>

  <!-- SCREEN 2: CHOOSE AN EVENT -->
  <div class="phone">
     <div class="logo"><img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-12-10 205712.png" alt="College logo" style="max-width:100%; max-height:100%"></div>
    <h1>SELECT AN EVENT</h1>
    <div class="list">
      <div class="row"><input type="radio" name="e" id="e1" checked><label for="e1" class="teal">Singing — Solo</label></div>
      <div class="row"><input type="radio" name="e" id="e2"><label for="e2" class="pink">Singing — Group</label></div>
      <div class="row"><input type="radio" name="e" id="e3"><label for="e3" class="purple">Dance — Solo</label></div>
      <div class="row"><input type="radio" name="e" id="e4"><label for="e4" class="blue">Dance — Group</label></div>
      <div class="row"><input type="radio" name="e" id="e5"><label for="e5" class="cyan">Ramp Walk</label></div>
    </div>
    <div class="spacer"></div>
    <button class="dark">NEXT</button>
  </div>

  <!-- SCREEN 3: REGISTRATION -->
  <div class="phone">
     <div class="logo"><img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-12-10 205712.png" alt="College logo" style="max-width:100%; max-height:100%"></div>
    <h1 style="color: #c2185b; margin: 24px 0 20px">REGISTRATION</h1>
    <form>
      <div class="field"><label for="a">First Name</label><input id="a"></div>
      <div class="field"><label for="b">Last Name</label><input id="b"></div>
      <div class="field"><label for="c">Register Number</label><input id="c"></div>
      <div class="field"><label for="d">Email ID</label><input id="d" type="email"></div>
      <div class="field"><label for="f">Phone Number</label><input id="f" type="tel"></div>
      <div class="field"><label for="g">Selected Event</label><input id="g"></div>
      <div class="spacer"></div>
      <button type="submit" class="blue">SUBMIT</button>
    </form>
  </div>

</div>
</body>
</html>
~~~


## OUTPUT:
<img width="557" height="339" alt="image" src="https://github.com/user-attachments/assets/a4f94d7f-d0c3-40b2-ad14-9fa8d3e03e4e" />



## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
