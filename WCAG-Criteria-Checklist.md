# WCAG 2.1 Level A Checklist

| # | Criteria | Status | Notes |
|---|---|---|---|
| 1.1.1 | Non-text Content | ✅ | `<canvas>` has `role="img"` and `aria-label`. Guides images have `alt` |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | N/A | No audio or video content |
| 1.2.2 | Captions (Prerecorded) | N/A | No video content |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | N/A | No video content |
| 1.3.1 | Info and Relationships | ✅ | All form inputs have matching `for`/`id` label associations including dynamic addworkout fields |
| 1.3.2 | Meaningful Sequence | ✅ | Reading order is logical |
| 1.3.3 | Sensory Characteristics | ✅ | No instructions rely on shape, colour, or position alone |
| 1.4.1 | Use of Color | ✅ | Success messages use `✓` prefix, errors use text — not colour alone |
| 1.4.2 | Audio Control | N/A | No audio |
| 2.1.1 | Keyboard | ✅ | Workout cards keyboard accessible, Escape closes modal, focus moves into modal on open |
| 2.1.2 | No Keyboard Trap | ✅ | No keyboard traps present |
| 2.1.4 | Character Key Shortcuts | N/A | No single-key shortcuts used |
| 2.2.1 | Timing Adjustable | N/A | No time limits on content |
| 2.2.2 | Pause, Stop, Hide | N/A | No auto-moving or blinking content |
| 2.3.1 | Three Flashes or Below Threshold | ✅ | No flashing content |
| 2.4.1 | Bypass Blocks | ✅ | Skip navigation link added to all pages with navbars |
| 2.4.2 | Page Titled | ✅ | All pages have descriptive `<title>` tags |
| 2.4.3 | Focus Order | ✅ | Focus order follows logical reading order |
| 2.4.4 | Link Purpose (In Context) | ✅ | Navbar links are descriptive |
| 2.4.7 | Focus Visible | ✅ | `focus-visible` outline styled in main.css |
| 2.5.1 | Pointer Gestures | N/A | No multi-point gestures required |
| 2.5.2 | Pointer Cancellation | ✅ | No actions trigger on pointer down |
| 2.5.3 | Label in Name | ✅ | Visible labels match accessible names |
| 2.5.4 | Motion Actuation | N/A | No motion-activated functionality |
| 3.1.1 | Language of Page | ✅ | `lang="en"` added to every page |
| 3.2.1 | On Focus | ✅ | No unexpected context changes on focus |
| 3.2.2 | On Input | ✅ | No unexpected changes triggered by input |
| 3.3.1 | Error Identification | ✅ | All error messages use `role="alert"` across all pages |
| 3.3.2 | Labels or Instructions | ✅ | All form labels associated via `for`/`id` including dynamic fields |
| 3.3.7 | Redundant Entry | ✅ | No repeated data entry required within a session |
| 4.1.2 | Name, Role, Value | ✅ | Modal has `role="dialog"`, `aria-modal`, focus moves to close button on open |

# Colours

When choosing the colour palette we considered readability and accessibility.The colours provide enough contrast between text and background elements, which helps ensure that the interface remains easy to read. Following WCAG accessibility recommendations means users can clearly see important elements such as buttons, headings, and navigation.Using darker colours like Charcoal for text and lighter colours like Toasted Almond for backgrounds helps improve visibility and overall usability.


```css
--toasted-almond: #EA8C55;
--rosy-copper: #C75146;
--brick-red: #AD2E24;
--dark-wine: #81171B;
--black-cherry: #540804;
--charcoal: #3B3738;
--accent-green: #6FA57A;
--accent-green-hover: #5c8f67;

--bg: #1a1517;
--surface: #2a2224;
--surface-raised: #332729;
--text-primary: #f0e8e0;
 --text-secondary: #a89890;
 --border: rgba(234, 140, 85, 0.15);
```

```css
Light mode:
--bg: #f5f0eb;
--surface: #ffffff;
--surface-raised: #ede8e3;
-text-primary: #1a1517;
--text-secondary: #5a4f4a;
--border: rgba(234, 140, 85, 0.3);
```

