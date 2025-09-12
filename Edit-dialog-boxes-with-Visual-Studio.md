This page explains how to edit dialog boxes with Visual Studio (used in developing WOLF RPG Editor).

## Why Visual Studio?

Resource Hacker and RisohEditor are well-known dialog editors, but both have a major drawback.
**That is, they can't edit in dialog units.**

The units for control size and position are dialog units (DLUs), not pixels.

> A DLU is based on the size of the dialog box font, normally 8-point MS Shell Dlg. A horizontal DLU is the average width of the dialog box font divided by four. A vertical DLU is the average height of the font divided by 8.
> — [How To: Layout Controls (C++) | Microsoft Learn](https://learn.microsoft.com/en-us/cpp/windows/arrangement-of-controls-on-dialog-boxes?view=msvc-170)

Most dialog boxes in WOLF RPG Editor use the 9-point Tahoma font. The specified font is MS Shell Dlg, but because it has the [DS_SHELLFONT](https://learn.microsoft.com/en-us/windows/win32/dlgbox/about-dialog-boxes) style, it becomes the Tahoma font.
(Note that although font changes are possible in versions 3.5 and later, changing the font in the editor options won't change the dialog units itself.)

In Resource Hacker and RisohEditor, when you press the arrow keys to change the size and position, the values don't change in dialog units. (They probably change in pixel units and are converted to dialog units.)
This causes the position and size to differ from what is expected, resulting in unintended collisions between controls and uneven alignment.
This isn't a big problem when adjusting a few controls, but it's quite troublesome and inefficient when editing an entire dialog box.

In addition, in Resource Hacker, you can't select overlapping controls such as those within a group box by clicking on them (instead, you end up selecting the group box itself), and there's a critical bug that sometimes causes the extended styles to be deleted.

### Advantages of Visual Studio

In Visual Studio, you can edit in dialog units, and you can select a control even it's within a group box.
Of course, the extended styles are never deleted, and Visual Studio is very stable.

Also, you can undo edits.

## Install

Install Visual Studio.

1. Download the installer from https://visualstudio.microsoft.com/ .
2. Run the installer and proceed with the installation.
3. Click **Desktop development with C++** to check it.  
  ![Visual Studio Installer](https://github.com/user-attachments/assets/9d9f209c-b3a3-43e8-a147-3c2ac5f1797f)
4. Select **Install**.
5. Once the installation is complete, the **Sign in to Visual Studio** window will be displayed. You can either sign in or skip.
6. Click **Start Visual Studio**.

## How to use

Here is how to actually edit the dialog boxes.

1. Launch Visual Studio.
2. Click **Continue without code**.  
  ![Continue without code](https://github.com/user-attachments/assets/c86a6e3b-baef-4d7c-8aaa-e1c7b831dd54)
3. Drag and drop the Editor.Lang.dll file.
4. Open a dialog box to edit from **Dialog**.  
  ![Select dialog box](https://github.com/user-attachments/assets/9a2570aa-8f94-4b32-8e09-95cd5102c589)
5. Edit the dialog box. (Details are described later)
6. Save changes by pressing Ctrl+S.

### Basic editing

Mainly do the following.

- **Left-click**: Select a control.
- **Ctrl+Click**: Select controls as the *dominant control*.
- **Shift+Click**: Select/deselect controls.
- **Click and drag**: Select all controls within the selection area.
- **Arrow keys**: Move the selected controls.
- **Shift+Arrow keys**: Resize the selected control. (Multiple selections aren't allowed. To resize multiple controls, use the buttons described later.)

The position and size are displayed in the lower right corner, so adjust while looking at these values.
(For example, when you extend the width of a control by 10, the controls to its right should also be shifted by 10. Of course, considering the margin, it isn't necessary for the values to be exactly the same.)

![Position and size](https://github.com/user-attachments/assets/618c5de8-b9e1-4ec6-ad95-de9eb1e00df7)

### Align or make same size

You can align and resize multiple controls using the buttons at the top.
When doing so, the position and size of the dominant control highlighted by the black squares will be used as a reference. (To change the dominant control, use Ctrl+Click.)

![Top buttons](https://github.com/user-attachments/assets/9b5d01c9-cb7e-4c3e-800f-9301d03fa946)

### Change style

You can change the style of the control in the **Properties Window**. To open it, select **View** > **Properties Window**.

![Properties Window](https://github.com/user-attachments/assets/3acf4e3b-9ac9-4d2c-8825-d76789051ec1)

The following two styles are often used:

- **Align Text**: Change the alignment of text.
- **Multiline**: Allow button or checkbox to span multiple lines.

### Points to note

When saving certain dialog boxes such as ID 188, they change from a DIALOGEX resource to a DIALOG resource.
This causes their dialog units to change, resulting in the dialog boxes becoming smaller.

(It seems that if no extended styles are used, Visual Studio automatically changes a dialog box to a DIALOG resource. The DS_SHELLFONT style only works with a DIALOGEX resource, so the font will change.)

In that case, open the edited dialog box in ResourceHacker and change the `DIALOG` to `DIALOGEX`.

![Edit DIALOG](https://github.com/user-attachments/assets/9e27e5c6-33f7-4da7-a358-0b289dce48a3)

## Merge into code

When merging into the code, open Editor.Lang.dll with ResourceHacker and simply copy and paste the resources of the edited dialog boxes into the appropriate locations.

If you have edited many dialog boxes, it's convenient to output the entire Dialog resource by selecting **Action** > **Save [ Dialog ] group to an RC file**.
