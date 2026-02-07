# Game Changes Request

This document outlines requested changes for Ariya Game v2.1

## 1. Start Screen - Enter Key Only

**Current Behavior**: Press any key or click to start
**Requested Change**: Only Enter key should start the game (not any key)

**Implementation Location**: `game.js` - `setupInput()` function
- Modify keyboard event listener to check specifically for `e.code === 'Enter'` when in OPENING state
- Remove or disable "any key" behavior
- Update UI text from "PRESS ANY KEY OR CLICK TO START" to "PRESS ENTER TO START"

**Files to Modify**:
- `game.js` (line ~516 in setupInput)
- `index.html` (opening screen overlay text)

---

## 2. Leaderboard Textbox - No Empty Submissions

**Current Behavior**: Empty textbox defaults to "Anonymous"
**Requested Change**: Never allow empty textbox submission

**Implementation Location**: `game.js` - name input validation
- Add validation to prevent submission if textbox is empty
- Disable "CONTINUE" button when textbox is empty
- Show visual feedback (e.g., red border) if user tries to submit empty name

**Files to Modify**:
- `game.js` (saveScore function and name input handling)
- Add real-time validation on input change

---

## 3. Leaderboard Textbox Placeholder

**Current Behavior**: Placeholder text is "amnon kotler"
**Requested Change**: Change placeholder to "Your Name"

**Implementation Location**: `index.html` - player name input field
- Find `<input id="playerNameInput">` element
- Update `placeholder` attribute from "amnon kotler" to "Your Name"

**Files to Modify**:
- `index.html` (game over success screen section)

---

## 4. Start Page Subtitle Text

**Current Behavior**:
```
"Build your brand and attract clients with an online portfolio
stacked with design features and AI capabilities."
```

**Requested Change**:
```
"Help Aria to create stunning websites"
```

**Implementation Location**: `index.html` - opening screen subtitle
- Find subtitle paragraph element in opening screen overlay
- Replace text content

**Files to Modify**:
- `index.html` (opening screen section)

---

## 5. Add Action Bar Asset at Top of Start Page

**Asset Path**: `assets/Action Bar - Section.png`
**Current Status**: Asset exists but not displayed
**Requested Change**: Display this asset at the top of the start page

**Implementation Details**:
- Load the image in game.js constructor (similar to other assets)
- Render in the opening screen state (top position)
- May need to create new rendering logic in `render()` function for opening screen
- Consider using `params.actionBarScale` and `params.actionBarYPosition` for positioning (these parameters already exist in params!)

**Files to Modify**:
- `game.js` (constructor - add image loading)
- `game.js` (render function - add drawing logic for opening screen)

**Existing Parameters Available**:
```javascript
actionBarScale: 0.9,
actionBarYPosition: 120,
```

---

## Implementation Priority

1. **Quick Fixes** (5-10 minutes):
   - Change 3: Placeholder text (simple text change)
   - Change 4: Subtitle text (simple text change)

2. **Medium Complexity** (15-30 minutes):
   - Change 1: Enter key only (requires event listener modification)
   - Change 2: Validate textbox (requires input validation logic)

3. **Requires Testing** (30-45 minutes):
   - Change 5: Add action bar asset (requires asset loading + rendering + positioning)

---

## Testing Checklist

After implementing changes, test:

- [ ] Enter key starts game from opening screen
- [ ] Other keys do NOT start game from opening screen
- [ ] Mouse click still works to start game (or remove if not wanted)
- [ ] Empty name input cannot be submitted
- [ ] "CONTINUE" button is disabled when textbox is empty
- [ ] Placeholder shows "Your Name" in leaderboard textbox
- [ ] Subtitle shows "Help Aria to create stunning websites"
- [ ] Action Bar asset displays at top of start screen
- [ ] Action Bar asset scales correctly on different screen sizes
- [ ] All existing functionality still works (no regressions)

---

## Notes

- The action bar parameters (`actionBarScale`, `actionBarYPosition`) already exist in the game's params object, suggesting this feature was partially implemented before
- Consider whether mouse click should still work alongside Enter key for starting the game
- The validation for empty textbox should provide clear user feedback (visual indication that input is required)
