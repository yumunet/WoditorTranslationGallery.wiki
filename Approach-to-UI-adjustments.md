This page explains the basic approach to adjusting the UI and offers some tips.

You can use Resource Hacker to edit dialog boxes, but I strongly recommend using Visual Studio for large changes.
For instructions, see [[Edit dialog boxes with Visual Studio]].

## Basic approach

The most important thing when adjusting the UI is to preserve the original layout as much as possible.

The original layout is designed for a reason. Related controls (UI elements such as buttons and checkboxes) are placed close together, and controls are aligned to the left to make them easy to read.
Changing this carelessly can make the UI harder to understand.

### Steps

In general, follow these steps when making adjustments:

1. Use the available space around the control to make it as wide as possible.
2. If that's not enough, calculate how much more width is needed, then:
    1. Widen the dialog box by that amount.
    2. Widen the control by the same amount.
    3. Move the controls to the right of the widened control by the same amount.
3. If the dialog box becomes too wide or the layout looks unbalanced:
    1. For buttons and checkboxes, consider splitting the text into multiple lines.
    2. Consider arranging controls vertically instead of horizontally.

A good example of step 3-2 is the Effect Command Window in the English version:

![Effect comparison](https://github.com/user-attachments/assets/5660dbe1-546d-4392-8d46-60f01d92cd98)

Of course, also consider shortening the translated text itself.

## Resizing the Command Window

The Command Window uses dialog box 204 as its base, with the dialog boxes for each command placed inside it.

To resize the Command Window, resize dialog box 204 and its control 1624, then resize the dialog boxes for each command to the same size as control 1624. Otherwise, gray margins will appear.

For the dialog box IDs of each command, see [[Dialog box list#commands]].
