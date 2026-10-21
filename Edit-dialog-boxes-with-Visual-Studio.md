This page explains how to edit dialog boxes using Visual Studio (which is used to develop WOLF RPG Editor).

## Why Visual Studio?

Resource Hacker and RisohEditor are well-known tools for editing dialog boxes, but both have a major drawback:
**They can't edit directly in dialog units (DLUs).**

The size and position of controls are measured in dialog units, not pixels.

> A DLU is based on the size of the dialog box font, normally 8-point MS Shell Dlg. A horizontal DLU is the average width of the dialog box font divided by four. A vertical DLU is the average height of the font divided by 8.
> — [How To: Layout Controls (C++) | Microsoft Learn](https://learn.microsoft.com/en-us/cpp/windows/arrangement-of-controls-on-dialog-boxes?view=msvc-170)

Most dialog boxes in WOLF RPG Editor use the 9-point Tahoma font. The specified font is MS Shell Dlg, but the [DS_SHELLFONT](https://learn.microsoft.com/en-us/windows/win32/dlgbox/about-dialog-boxes) style causes Tahoma to be used instead.
(Note that since version 3.5, you can change the font in the editor options, but this doesn't change the dialog units.)

In Resource Hacker and RisohEditor, pressing the arrow keys to move or resize controls doesn't change their values directly in dialog units. (They seem to use pixels and then convert the values to dialog units.)
As a result, controls may end up in unexpected positions or sizes, causing overlaps and uneven alignment.
This isn't a big problem when adjusting a few controls, but it becomes troublesome and inefficient when editing an entire dialog box.

In addition, Resource Hacker doesn't let you select controls inside a group box by clicking on them (the group box itself gets selected instead). It also has a serious bug that sometimes causes extended styles to be deleted.

### Advantages of Visual Studio

In Visual Studio, you can move and resize controls in dialog units, and you can select controls even when they're inside a group box.
It also preserves extended styles and is very stable.

You can also undo edits.

## Install

First, install Visual Studio.

1. Download the installer from https://visualstudio.microsoft.com/ .
2. Run the installer and proceed with the installation.
3. Check **Desktop development with C++**.  
  ![Visual Studio Installer](https://github.com/user-attachments/assets/9d9f209c-b3a3-43e8-a147-3c2ac5f1797f)
4. Select **Install**.
5. Once the installation is complete, the **Sign in to Visual Studio** window will appear. You can sign in or skip this step.
6. Click **Start Visual Studio**.

## How to use

Here's how to edit dialog boxes.

1. Launch Visual Studio.
2. Click **Continue without code**.  
  ![Continue without code](https://github.com/user-attachments/assets/c86a6e3b-baef-4d7c-8aaa-e1c7b831dd54)
3. Drag and drop the Editor.Lang.dll file into Visual Studio.
4. Open the dialog box you want to edit from **Dialog**.  
  ![Select dialog box](https://github.com/user-attachments/assets/9a2570aa-8f94-4b32-8e09-95cd5102c589)
5. Edit the dialog box (see below for details).
6. Press Ctrl+S to save your changes.

### Basic editing

These are the main editing actions:

- **Left-click**: Select a control.
- **Ctrl+Click**: Select a control as the *dominant control*.
- **Shift+Click**: Select or deselect controls.
- **Click and drag**: Select all controls within the selection area.
- **Arrow keys**: Move the selected controls.
- **Shift+Arrow keys**: Resize the selected control. (This only works when one control is selected. To resize multiple controls, use the buttons described below.)

The position and size are shown in the lower-right corner. Check these values while making adjustments.
(For example, if you increase the width of a control by 10 units, you should also move the controls to its right by 10 units. Of course, the values don't need to be exactly the same if you need to adjust the spacing.)

![Position and size](https://github.com/user-attachments/assets/618c5de8-b9e1-4ec6-ad95-de9eb1e00df7)

### Align controls or make them the same size

You can use the buttons at the top to align multiple controls or make them the same size.
The control marked with black squares is the *dominant control*, and its position and size are used as a reference. (To change the dominant control, use Ctrl+Click.)

![Top buttons](https://github.com/user-attachments/assets/9b5d01c9-cb7e-4c3e-800f-9301d03fa946)

### Change styles

You can change a control's styles in Properties. To open it, select **View** > **Properties Window**.

![Properties Window](https://github.com/user-attachments/assets/3acf4e3b-9ac9-4d2c-8825-d76789051ec1)

The following two settings are often useful:

- **Align Text**: Change the alignment of text.
- **Multiline**: Allow text on buttons or checkboxes to span multiple lines.

### Points to note

When you save certain dialog boxes, such as ID 188, Visual Studio changes them from DIALOGEX resources to DIALOG resources.
This changes how dialog units are calculated, causing the dialog boxes to become smaller.

(It seems that Visual Studio automatically changes a dialog box to a DIALOG resource if no extended styles are used. Since DS_SHELLFONT only works with DIALOGEX, the font also changes.)

In that case, open the edited dialog box in Resource Hacker and change `DIALOG` to `DIALOGEX`.

![Edit DIALOG](https://github.com/user-attachments/assets/9e27e5c6-33f7-4da7-a358-0b289dce48a3)

## Merge into code

To merge the changes into the code, open Editor.Lang.dll in Resource Hacker and copy and paste the edited dialog box resources into the appropriate locations.

If you've edited many dialog boxes, it's convenient to export the entire Dialog resource by selecting **Action** > **Save [ Dialog ] group to an RC file**.
