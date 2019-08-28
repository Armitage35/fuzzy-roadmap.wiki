# Modal

## Modal types

This project will have 5 uses for modals:

- Create epics
- Epic details
- Settings
- Backlog
- Report

## Technical structure

The modal will be comprised of two different components:

- The modal structure (in charge of the general layout)
- Modal contents (one per modal type)

The modal content will be loaded as a component inside of the modal layout.

## Create epic modal

### Look & feel

For look & feel we want to get to something resembling the following:

- ![Our modal inspiration](https://cdn.dribbble.com/users/43426/screenshots/5481292/newcourse-4_4x.png)

## Settings modal

The objective of the settings modal is to handle the user object. For more details about this object, refer to this documentation: [user object structure](https://github.com/Armitage35/fuzzy-roadmap/wiki/User-object-structure).

As such, we need to control the following properties:

- email -> String
- profile picture -> String
- theme -> dropdown
- language -> dropdown
- tracking preference -> checkbox
- move epics to backlog after -> dropdown
