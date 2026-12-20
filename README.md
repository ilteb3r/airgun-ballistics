# Airgun ballistics

A ballistics calculator for airgun shooting that works offline at the range.

- **Mildot ranging** at any scope magnification. On second focal plane scopes it corrects for the power the dots are true at.
- **Scope clicks** to dial for pellet drop and wind drift. Clicks can be ¼ in at 100 yd, ¼ MOA or 0.1 mil.
- **Holdover in dots**, if you'd rather hold than dial.
- **Wind dial** showing where the wind comes from and where it blows, with wind in mph, km/h or m/s and temperature in °F or °C.
- **Shot correction**: tap where your pellets landed on an A4 sheet with a 1 cm grid, and it tells you the clicks to move your group onto the aim point.
- **Dope card** with a Copy button.
- **Trajectory chart** with both zero crossings and the range where the pellet stays inside your kill zone.
- **Finds your BC** from two chrono readings.
- **Saved setups** for each rifle and pellet.

The maths is a point-mass model with the G1 drag curve, corrected for temperature and altitude. Check the card on paper at the range and adjust the BC until it matches your hits.

## Install on your phone

1. Open the GitHub Pages address of this repository on your phone, with signal.
2. Add it to your home screen:
   - **iPhone:** in Safari, tap Share, then Add to Home Screen.
   - **Android:** in Chrome, open the menu, then tap Install app.
3. Open it once with signal. After that it opens and works with no signal.

## Hosting

The app is plain static files with no build step. To host it, go to Settings → Pages, choose "Deploy from a branch", then `main` and `/ (root)`.

When you change any file, also bump `VERSION` in `sw.js`. Otherwise installed copies keep the old files.
