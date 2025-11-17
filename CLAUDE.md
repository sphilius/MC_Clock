# CLAUDE.md - AI Assistant Guide for MC_Clock

**Last Updated:** 2025-11-17
**Project:** MC_Clock - Minecraft-Themed Raspberry Pi Clock
**Repository:** https://github.com/Concept-Bytes/MC_Clock

---

## Purpose of This Document

This file provides AI coding assistants (like Claude, GitHub Copilot, etc.) with essential context about the MC_Clock codebase, including structure, conventions, known issues, and development workflows. Following these guidelines will ensure consistency and prevent common mistakes.

---

## Project Overview

### What is MC_Clock?

MC_Clock is a Python application that turns a Raspberry Pi 5 with a 5-inch round display into a functional Minecraft-themed clock. It displays the current time by rotating the iconic Minecraft clock/sun texture to match the time of day.

### Key Concepts

1. **Time-to-Rotation Mapping**: Time is converted to rotation angle where:
   - 12:00 PM (noon) = 0° (sun at top)
   - 6:00 PM = 90°
   - 12:00 AM (midnight) = 180° (moon at bottom)
   - 6:00 AM = 270°

2. **Grid-Based Resampling**: The rotated image is divided into a 10×10 grid, and each cell is filled with its most common color to create a blocky Minecraft aesthetic and reduce rotation artifacts.

3. **Pre-scaling Optimization**: The 26×26 pixel texture is upscaled to 2700×2700 before rotation, then cropped back to 1080×1080 to maintain quality.

### Project Status

**⚠️ CRITICAL: The project currently has two blocking bugs:**
1. `DEBUG = True` is hardcoded (line 13 of clock.py), preventing real-time display
2. Angle calculation divides by 24 instead of 12 (line 58), causing incorrect rotation

See UPDATES.md for complete status analysis.

---

## Codebase Structure

### Repository Layout

```
MC_Clock/
├── README.md              # User-facing documentation
├── UPDATES.md             # Detailed project status report
├── CLAUDE.md              # This file - AI assistant guide
├── LICENSE                # MIT License (to be added)
├── requirements.txt       # Python dependencies (to be added)
│
├── clock.py               # Main application (PRODUCTION)
├── clock_test.py          # Animation demo (NOT a test suite)
├── clock.ipynb            # Jupyter development notebook
│
├── mapped2.png            # Minecraft clock texture (26×26px)
└── dial.jpg               # Alternate texture (currently unused)
```

### File Purposes

| File | Purpose | When to Edit |
|------|---------|-------------|
| `clock.py` | Production clock application | Fixing bugs, adding features |
| `clock_test.py` | Continuous rotation demo | Testing visual changes |
| `clock.ipynb` | Algorithm development | Prototyping new features |
| `mapped2.png` | Active clock texture | Never (unless replacing asset) |
| `dial.jpg` | Unknown/unused | Investigate before using |

---

## Code Architecture

### Main Application Flow (clock.py)

```
1. Initialization
   ├── Import libraries (pygame, PIL, numpy, datetime, Counter)
   ├── Set configuration constants
   ├── Initialize pygame with fullscreen display
   ├── Load and pre-scale texture image
   └── Create pygame clock for FPS control

2. Main Loop (60 FPS)
   ├── Event Handling
   │   └── Check for quit events (ESC, Q, QUIT)
   │
   ├── Time Calculation
   │   ├── Get current time (or debug time)
   │   ├── Convert to fractional hours
   │   └── Calculate rotation angle
   │
   ├── Image Processing
   │   ├── Rotate pre-scaled image
   │   ├── Crop to display size (1080×1080)
   │   └── Convert to numpy array
   │
   ├── Grid Resampling
   │   ├── Divide into 10×10 grid
   │   ├── Find most common color per cell
   │   └── Fill resampled canvas
   │
   ├── Rendering
   │   ├── Convert numpy array to pygame surface
   │   ├── Blit to screen
   │   └── Flip display
   │
   └── FPS Control (60 FPS target)

3. Cleanup
   └── pygame.quit() and sys.exit()
```

### Key Algorithms

#### Time-to-Angle Conversion

```python
# Get time
now = datetime.now()
hours = now.hour + now.minute / 60  # Fractional hours (0-24)

# Convert to 12-hour format
if hours >= 12:
    hours -= 12  # Now 0-12

# Calculate angle (BUGGY: should divide by 12, not 24)
angle = (hours / 24) * 360  # Maps to 0-360 degrees
angle = 360 - angle  # Reverse direction
```

**⚠️ BUG:** After converting to 12-hour (0-12), dividing by 24 only uses half the circle. Should be `(hours / 12) * 360`.

#### Grid Resampling Algorithm

```python
# For each cell in 10×10 grid
for row in range(GRID_SIZE):
    for col in range(GRID_SIZE):
        # Extract cell region
        cell = canvas[start_row:end_row, start_col:end_col]

        # Flatten to 1D and find most common color
        cell_flat = cell.reshape(-1, cell.shape[-1])
        most_common_color = Counter(map(tuple, cell_flat)).most_common(1)[0][0]

        # Fill entire cell with that color
        resampled_canvas[start_row:end_row, start_col:end_col] = most_common_color
```

---

## Configuration Constants

### Located at Top of clock.py

```python
IMAGE_PATH = 'mapped2.png'      # Path to texture (NEEDS FIX: should be absolute)
WINDOW_SIZE = 1080              # Display resolution (square)
GRID_SIZE = 10                  # Grid cells per dimension (10×10 = 100 cells)
SCALING_FACTOR = 2.5            # Upscale multiplier (26 → 65 → 2700 pixels)
DEBUG = True                    # Debug mode flag (NEEDS FIX: should be False)

# Debug configuration (only used when DEBUG = True)
debug_hours = 6                 # Test hour (0-23)
debug_minutes = 0               # Test minute (0-59)
```

### Derived Values

```python
cell_size = WINDOW_SIZE // GRID_SIZE  # 1080 // 10 = 108 pixels
new_size = int(WINDOW_SIZE * SCALING_FACTOR)  # 1080 * 2.5 = 2700 pixels
```

---

## Development Workflows

### Making Changes

#### 1. Fixing Bugs

**Before making changes:**
- Read UPDATES.md to understand known issues
- Check if bug is already documented
- Understand the impact of the change

**When fixing bugs:**
- Fix one bug at a time
- Test thoroughly
- Update UPDATES.md if bug was previously unknown
- Use descriptive commit messages

**Example workflow:**
```bash
# Make the fix in clock.py
# Test locally (if possible)
git add clock.py
git commit -m "Fix: Correct angle calculation by dividing by 12 instead of 24"
git push
```

#### 2. Adding Features

**Before adding features:**
- Check if feature aligns with project goals
- Consider hardware constraints (Raspberry Pi 5, 1080×1080 display)
- Plan for backward compatibility

**When adding features:**
- Update configuration constants if needed
- Maintain 60 FPS performance
- Add error handling
- Document in code comments
- Update README.md with new features
- Update UPDATES.md if significant

#### 3. Refactoring

**Safe to refactor:**
- Extracting functions for readability
- Adding type hints
- Improving variable names
- Adding docstrings

**Requires testing:**
- Changing algorithms (especially grid resampling)
- Modifying time calculations
- Altering image processing pipeline

**When refactoring:**
- Preserve existing functionality
- Maintain performance
- Add comments explaining complex sections
- Consider creating tests first

---

## Coding Conventions

### Python Style

**Follow these patterns (observed in existing code):**

1. **Naming Conventions:**
   - `UPPER_CASE` for constants: `IMAGE_PATH`, `WINDOW_SIZE`, `GRID_SIZE`
   - `snake_case` for variables: `cell_size`, `new_size`, `rotated_image`
   - `snake_case` for functions (if added)

2. **Import Organization:**
   ```python
   # Standard library
   import sys
   from datetime import datetime
   from collections import Counter

   # Third-party
   import pygame
   import numpy as np
   from PIL import Image
   ```

3. **Constants at Top:**
   - All configuration in one section
   - Clear separation from logic
   - Grouped by purpose

4. **Comments:**
   - Use section headers: `# Event handling`
   - Explain why, not what
   - Keep concise

### Performance Patterns

**DO:**
- Pre-compute expensive operations outside loops
- Reuse calculated values
- Use numpy for array operations
- Profile before optimizing

**DON'T:**
- Reload images in main loop
- Recalculate constants every frame
- Use Python loops for pixel operations if numpy works
- Optimize prematurely

### Error Handling

**Currently missing - add when fixing:**

```python
# File operations
try:
    image = Image.open(IMAGE_PATH)
except FileNotFoundError:
    print(f"Error: Could not find image at {IMAGE_PATH}")
    sys.exit(1)
except Exception as e:
    print(f"Error loading image: {e}")
    sys.exit(1)

# Pygame initialization
try:
    screen = pygame.display.set_mode((WINDOW_SIZE, WINDOW_SIZE), pygame.FULLSCREEN)
except pygame.error as e:
    print(f"Error initializing display: {e}")
    print("Note: This application requires a display. Cannot run headless.")
    sys.exit(1)
```

---

## Known Issues and Pitfalls

### Critical Issues (Fix Before Use)

1. **DEBUG Mode Enabled**
   - **Location:** clock.py:13
   - **Fix:** Change `DEBUG = True` to `DEBUG = False`
   - **Impact:** Clock shows 6:00 AM instead of real time

2. **Angle Calculation Bug**
   - **Location:** clock.py:58
   - **Fix:** Change `(hours / 24)` to `(hours / 12)`
   - **Impact:** Clock only rotates through 180° instead of 360°

### Design Decisions to Preserve

1. **Pre-scaling:** Image is scaled BEFORE rotation, not after. This is intentional for quality.
2. **Grid resampling:** The blocky aesthetic is a feature, not a bug.
3. **NEAREST resampling:** Preserves pixel art style of Minecraft texture.
4. **Rotation direction:** `360 - angle` reverses rotation to match Minecraft's clock.

### Common Mistakes to Avoid

1. **Don't change GRID_SIZE without testing** - Performance may degrade with larger grids
2. **Don't use BILINEAR/BICUBIC resampling** - Will blur pixel art
3. **Don't move expensive operations into main loop** - Will kill FPS
4. **Don't hardcode new paths** - Use os.path or pathlib for cross-platform compatibility
5. **Don't assume pygame is installed** - Add to requirements.txt

---

## Testing Guidelines

### Currently No Tests Exist

**High-priority test needs:**

1. **Angle Calculation Tests**
   ```python
   # Test cases to implement
   assert calculate_angle(0, 0) == 0     # Midnight → 180° (after reversal)
   assert calculate_angle(6, 0) == 90    # 6 AM → 270° (after reversal)
   assert calculate_angle(12, 0) == 0    # Noon → 0°
   assert calculate_angle(18, 0) == 90   # 6 PM → 90°
   ```

2. **Grid Resampling Tests**
   - Verify cell boundaries are correct
   - Check color counting logic
   - Test edge cases (all same color, all different colors)

3. **Image Processing Tests**
   - Verify rotation angles
   - Check crop dimensions
   - Test scaling factor

### Manual Testing Checklist

When making changes, verify:
- [ ] Clock displays and runs at ~60 FPS
- [ ] ESC and Q keys exit cleanly
- [ ] No crashes or errors in console
- [ ] Rotation matches expected time
- [ ] Grid resampling creates blocky effect
- [ ] Image stays centered
- [ ] Performance is smooth

### Hardware Testing

**Cannot be fully tested without:**
- Raspberry Pi 5
- 5-inch round display
- Proper display drivers

**If you don't have hardware:**
- Test in windowed mode (remove `pygame.FULLSCREEN`)
- Use desktop display for basic functionality
- Note in commit that hardware testing needed

---

## Dependency Management

### Current Dependencies

```
pygame>=2.5.0      # Graphics and display
Pillow>=10.0.0     # Image manipulation
numpy>=1.24.0      # Array operations
```

**⚠️ TODO:** Create requirements.txt with these versions

### Adding New Dependencies

**Before adding a dependency:**
1. Check if functionality can be achieved with existing libraries
2. Consider Raspberry Pi compatibility
3. Verify license compatibility (project is MIT)
4. Check package size and installation complexity

**When adding a dependency:**
1. Add to requirements.txt with version constraint
2. Document why it's needed in commit message
3. Update README.md installation section
4. Test on Raspberry Pi if possible

---

## Git Workflow

### Branch Strategy

**Current:** Working on feature branch `claude/document-repo-status-01DREiSHFJde7qJwDNfbM5Bw`

**Standard workflow:**
1. Create feature branch from main: `git checkout -b feature/description`
2. Make changes and commit with clear messages
3. Push to origin: `git push -u origin feature/description`
4. Create pull request for review
5. Merge to main after testing

### Commit Message Format

**Use conventional commits:**

```
<type>: <description>

[optional body]
```

**Types:**
- `fix:` - Bug fixes
- `feat:` - New features
- `docs:` - Documentation changes
- `refactor:` - Code refactoring
- `perf:` - Performance improvements
- `test:` - Adding tests
- `chore:` - Maintenance tasks

**Examples:**
```
fix: Set DEBUG to False to enable real-time clock display

feat: Add configuration file support for customization

docs: Update README with detailed installation steps

refactor: Extract grid resampling into separate function
```

### What to Commit

**DO commit:**
- Source code changes (.py files)
- Documentation (README.md, UPDATES.md, CLAUDE.md)
- Configuration files (requirements.txt, LICENSE)
- Jupyter notebooks if they contain useful development notes

**DON'T commit:**
- `__pycache__/` directories
- `.pyc` files
- Virtual environment folders (venv/, env/)
- IDE-specific files (.vscode/, .idea/)
- Large binary files (unless assets like textures)
- Temporary files

**Consider adding .gitignore:**
```
__pycache__/
*.pyc
venv/
env/
.vscode/
.idea/
*.swp
*.swo
```

---

## File Path Management

### Current Issue

```python
IMAGE_PATH = 'mapped2.png'  # Relative path - FRAGILE
```

**Problem:** Fails if script is run from different directory.

### Recommended Pattern

```python
import os
from pathlib import Path

# Get the directory where this script is located
SCRIPT_DIR = Path(__file__).parent

# Build path relative to script location
IMAGE_PATH = SCRIPT_DIR / 'mapped2.png'

# Or using os.path
SCRIPT_DIR = os.path.dirname(os.path.abspath(__file__))
IMAGE_PATH = os.path.join(SCRIPT_DIR, 'mapped2.png')
```

**When to use each:**
- `pathlib.Path`: Modern, cleaner syntax, Python 3.4+
- `os.path`: Older style, more widely recognized

---

## Performance Considerations

### Current Performance Profile

**Expensive Operations (in main loop):**
1. `scaled_image_bigger.rotate(angle)` - PIL rotation
2. `rotated_image_bigger.crop(...)` - Image cropping
3. Grid resampling loop (100 iterations × color counting)
4. `pygame.surfarray.make_surface(...)` - Array to surface conversion

**Optimizations Already In Place:**
- Pre-scaling outside loop (good!)
- Reusing cell_size and new_size (good!)
- Using NEAREST resampling (faster than BILINEAR)

### Optimization Opportunities

**If FPS drops below 60:**

1. **Cache rotated images** - LRU cache for common angles
2. **Reduce grid size** - Test with 8×8 or 5×5 grid
3. **Use lookup table** - Pre-compute rotations for each minute
4. **Parallel processing** - Process grid cells in parallel
5. **GPU acceleration** - Use pygame-ce or OpenGL

**Before optimizing:**
- Profile with `cProfile` or `line_profiler`
- Test on actual Raspberry Pi 5 hardware
- Confirm FPS is actually a problem

### Memory Considerations

**Approximate memory usage:**
- Scaled image (2700×2700×3): ~22 MB
- Canvas (1080×1080×3): ~3.5 MB
- Resampled canvas (1080×1080×3): ~3.5 MB
- Total: ~30 MB (negligible on Raspberry Pi 5 with 4-8 GB RAM)

---

## Hardware-Specific Notes

### Raspberry Pi 5 Considerations

1. **Display Configuration:**
   - 5-inch round display (1080×1080)
   - May require custom display drivers
   - Check `/boot/config.txt` for display settings

2. **Performance:**
   - Quad-core ARM Cortex-A76
   - Should easily handle 60 FPS
   - GPU acceleration available via OpenGL ES

3. **Auto-Start Setup:**
   - Needs systemd service file
   - Should run after display is ready
   - Include restart on failure

### Display Driver Notes

**⚠️ Not documented in current repo**

**Likely requirements:**
- Custom HDMI/DSI configuration
- Rotation settings for round display
- Framebuffer configuration

**When adding display setup:**
- Document required kernel modules
- Include `/boot/config.txt` settings
- Provide troubleshooting steps

---

## Debugging Tips

### Debug Mode Usage

```python
# In clock.py
DEBUG = True
debug_hours = 12    # Noon
debug_minutes = 0

# Run clock.py - clock will be frozen at 12:00 PM
```

**Use debug mode to:**
- Test specific times (midnight, noon, 6 AM, 6 PM)
- Verify rotation angles
- Check visual appearance at different times
- Develop without waiting for time to pass

### Common Issues and Solutions

**Problem:** Clock doesn't update
- **Check:** Is `DEBUG = True`? Set to `False`
- **Check:** Is the main loop running? Add print statement

**Problem:** Image doesn't appear
- **Check:** Is `mapped2.png` in the same directory?
- **Check:** Is path correct? Add file existence check
- **Check:** Are PIL and pygame installed?

**Problem:** Rotation is wrong
- **Check:** Angle calculation (should divide by 12, not 24)
- **Check:** Time zone - is system time correct?
- **Check:** 12/24 hour conversion logic

**Problem:** FPS is low
- **Check:** Are expensive operations in main loop?
- **Check:** Grid size - try reducing GRID_SIZE
- **Profile:** Use `clock.tick(60)` to measure actual FPS

### Logging Recommendations

**Add logging for debugging:**

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s'
)

# In main loop
logging.debug(f"Current time: {hours:.2f}, Angle: {angle:.2f}")
```

---

## Extending the Project

### Potential Features

**Display Enhancements:**
- Add Minecraft-style HUD elements
- Show digital time in corner
- Add moon phases for night time
- Weather effects (rain, snow)

**Configuration:**
- Config file (JSON/YAML)
- Command-line arguments
- Web interface for settings
- Multiple clock texture options

**Hardware Integration:**
- Temperature display
- Light sensor for auto-brightness
- Motion sensor to wake display
- NeoPixel LED ring around display

**Software Features:**
- Alarm functionality
- Time zone support
- Sync with Minecraft server time
- Screenshot/timelapse mode

### Architecture for Extensions

**If adding features, consider:**

1. **Modularization:**
   ```python
   # clock.py becomes main entry point
   # Create modules:
   - clock/display.py       # Rendering logic
   - clock/time_calc.py     # Time calculations
   - clock/config.py        # Configuration management
   - clock/effects.py       # Visual effects
   ```

2. **Configuration System:**
   ```python
   # config.json
   {
     "display": {
       "size": 1080,
       "fullscreen": true,
       "fps": 60
     },
     "grid": {
       "size": 10,
       "resampling": true
     },
     "clock": {
       "texture": "mapped2.png",
       "show_digital": false
     }
   }
   ```

3. **Plugin System:**
   - Allow custom textures
   - Modular effects
   - Theme support

---

## Questions to Ask When Modifying Code

### Before Making Changes

1. **Does this fix a documented bug?**
   - Check UPDATES.md for known issues
   - Verify the bug still exists

2. **Does this align with project goals?**
   - Is this a Minecraft clock feature?
   - Does it work on Raspberry Pi 5?

3. **Will this affect performance?**
   - Does it add operations to main loop?
   - Can it be pre-computed or cached?

4. **Is error handling needed?**
   - Can this operation fail?
   - What happens on failure?

5. **Does documentation need updating?**
   - README.md for user-facing changes
   - UPDATES.md for status changes
   - This file (CLAUDE.md) for structural changes

### After Making Changes

1. **Does it work?**
   - Test locally if possible
   - Check console for errors

2. **Is code readable?**
   - Are variable names clear?
   - Are comments needed?

3. **Is it consistent?**
   - Follows existing naming conventions?
   - Matches code style?

4. **Is it documented?**
   - Commit message is descriptive?
   - User-facing changes in README?

---

## Quick Reference

### Key Files at a Glance

| File | Lines | Purpose | Modify Often? |
|------|-------|---------|---------------|
| clock.py | 111 | Main application | Yes |
| clock_test.py | 97 | Animation demo | Rarely |
| clock.ipynb | - | Development notebook | Yes (for prototyping) |
| README.md | 46 | User documentation | Sometimes |
| UPDATES.md | - | Status report | After major changes |
| CLAUDE.md | - | This file | After structural changes |

### Critical Line Numbers (clock.py)

| Lines | Content | Notes |
|-------|---------|-------|
| 1-6 | Imports | Standard ordering |
| 8-17 | Configuration | All constants here |
| 13 | DEBUG flag | ⚠️ Currently True, should be False |
| 26 | Image loading | Needs error handling |
| 38-108 | Main loop | Core logic |
| 48-52 | Time retrieval | Debug vs real time |
| 54-59 | Angle calculation | ⚠️ Bug on line 58 |
| 64-72 | Image rotation/crop | Performance-critical |
| 80-98 | Grid resampling | Unique algorithm |

### Command Quick Reference

```bash
# Run the clock
python3 clock.py

# Run the animation demo
python3 clock_test.py

# Install dependencies (once requirements.txt exists)
pip install -r requirements.txt

# Check Python version
python3 --version

# Test import
python3 -c "import pygame, PIL, numpy; print('All imports OK')"
```

---

## AI Assistant Checklist

When assisting with this project, ensure:

- [ ] You've read this entire CLAUDE.md file
- [ ] You've checked UPDATES.md for known issues
- [ ] You understand the two critical bugs (DEBUG=True, angle/24)
- [ ] You know the grid resampling algorithm is intentional
- [ ] You won't break the pre-scaling optimization
- [ ] You'll use proper file path handling (not relative paths)
- [ ] You'll add error handling where missing
- [ ] You'll maintain 60 FPS performance
- [ ] You'll follow existing naming conventions
- [ ] You'll write clear commit messages
- [ ] You'll update documentation when needed

---

## Contact and Contribution

### Project Maintainer

**Repository:** https://github.com/Concept-Bytes/MC_Clock
**License:** MIT (LICENSE file to be added)
**Issues:** Use GitHub Issues for bug reports and feature requests

### Contributing

**Before submitting changes:**
1. Test thoroughly (manually, and with tests if available)
2. Update documentation (README, UPDATES, CLAUDE if needed)
3. Follow commit message conventions
4. Ensure code matches existing style

**For AI assistants:**
- Document your reasoning in commit messages
- Note if hardware testing is required
- Flag potential breaking changes
- Suggest follow-up tasks if applicable

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2025-11-17 | Initial CLAUDE.md creation with comprehensive guide |

---

## Additional Resources

### Relevant Documentation

- [Pygame Documentation](https://www.pygame.org/docs/)
- [Pillow Documentation](https://pillow.readthedocs.io/)
- [NumPy Documentation](https://numpy.org/doc/)
- [Raspberry Pi Documentation](https://www.raspberrypi.com/documentation/)

### Minecraft Clock Mechanics

- Minecraft clock texture rotates through full 360° cycle
- Represents day/night cycle (20 minutes in-game)
- In real clock: 12 hours = 360°, 1 hour = 30°

### Python Best Practices

- [PEP 8 Style Guide](https://pep8.org/)
- [PEP 257 Docstring Conventions](https://www.python.org/dev/peps/pep-0257/)
- [Type Hints (PEP 484)](https://www.python.org/dev/peps/pep-0484/)

---

**End of CLAUDE.md**

*This guide should be updated whenever significant architectural or workflow changes are made to the project.*
