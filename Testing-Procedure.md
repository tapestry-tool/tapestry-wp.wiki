Our testing consists of 3 types of tests:
1. **Unit tests**: Testing the actual feature introduced in a branch
2. **Integration tests**: Testing how the new feature in a branch affects other features
3. **System tests**: Testing everything in the system before a release

The checklist below is a list of things we need to test when doing _system testing_. For _integration testing_, the person working on a branch can decide which tests in the checklist to run, depending which parts of the code have been touched by the new feature. 

# Process when working on a branch:
1. Finish working on the branch
2. Make a list of new things needing testing for that branch and add those tests to this document
3. Perform those unit tests and fix any issues
4. Perform integration testing on your branch using a subset of the checklist below
5. Once all issues are fixed, do a final unit test and assign for code review

# Initial setup

For local testing, it's recommended you create a few tapestries to use for testing. These tapestries must utilize all the functionalities added in to test. If you find that a new or existing item on the checklist doesn't have a testable item, add it in right away into one of your tapestries. Recommend having some tapestries set up to test the `tyde` branch and some for testing `master`.

# Testing checklist
For all the features, please have your developer console open and ensure no errors are popping up
## Author side
## General
- [ ] Should be able to add root node
- [ ] Should be able to add multiple child nodes
- [ ] Newly added and existing nodes must be draggable and viewable
- [ ] Should be able to delete a leaf node (only 1 link) without causing issues to the tapestry
- [ ] Should be able to delete a link if the nodes it's connected to all have at least one other link attached to them
### Node Content
- [ ] Should be able to edit content fields (for different types) and see the changes applied
### Node Appearance
- [ ] Should show a thumbnail if a thumbnail url is passed
- [ ] Should hide node title/progress bar/media button if their respective inputs are checked
### Node Permissions
- [ ] Should hide node and associated links if user does not have read access
- [ ] Should hide edit button if user does not have write access
- [ ] Should hide add button if user does not have add access
## User side
- [ ] Should be able to view tapestry, change root node, and drag nodes around
- [ ] Should be able to click on media icon to open node in lightbox
- [ ] Fullscreen items should display fullscreen
- [ ] Should be able to view all types of content types
- [ ] Should be able to complete a gravity form or H5P audio quiz at the end of a video
- [ ] New gravity form entries / submissions must show up in the backend for the admin
