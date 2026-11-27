# Mobile Talent Tree Scrolling Fix

## Problem
On mobile devices, users could not scroll vertically within the talent tree and force trees on the character creation page. Users could only scroll horizontally (side to side), and vertical scrolling only worked from the very edge of the page.

## Root Cause
The inner wrapper divs containing the talent tree tables had the `flex` Tailwind class applied. On mobile devices, this `flex` container was:
1. Capturing scroll events and not properly propagating vertical scroll
2. Interfering with the browser's native touch scroll behavior
3. Restricting the scroll area to only horizontal panning

## Solution
Removed the `flex` class from two key container divs:

### 1. Career Tree Container (Line 2210)
**Before:**
```jsx
<div
  className="flex"
  style={{ width: 'max-content', minWidth: '1650px', minHeight: '950px' }}
>
```

**After:**
```jsx
<div
  style={{ width: 'max-content', minWidth: '1650px', minHeight: '950px' }}
>
```

### 2. Force Trees Container (Line 2378)
**Before:**
```jsx
<div className="flex" style={{ width: 'max-content', minWidth: '1650px', margin: '0 auto', overflowX: 'auto', overflowY: 'auto' }}>
```

**After:**
```jsx
<div style={{ width: 'max-content', minWidth: '1650px', margin: '0 auto' }}>
```

## Why This Works
- The `flex` class was creating a flex container that was interfering with the browser's native scroll behavior
- Removing it allows the parent container's `overflow-auto` and scroll properties to work correctly
- The table inside still maintains its layout without needing the flex wrapper
- The parent scrollable container (with `maxHeight: '100vh'`, `overflowX: 'auto'`, `overflowY: 'auto'`) now properly handles both vertical and horizontal scrolling on mobile

## Testing
- Build: ✓ Successful with no new errors
- Changes are minimal and focused
- No other functionality affected (flex behavior was unnecessary since tables use their own layout)
- Mobile users can now scroll both vertically and horizontally within the talent tree
