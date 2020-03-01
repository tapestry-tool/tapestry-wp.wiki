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
 
### Author's Side
#### Basic Node Management 
- Should be able to add root node
- Root node should be draggable and viewable
- Should be able to click media button on root node to open content
- Should be able to click edit button to open author menu
- Should be able to click add button to open new node menu
- Should be able to add multiple child nodes
- Should be able to add children to those child nodes (3 length)
- Newly added and existing nodes must be draggable and viewable
- Should be able to create new link between any two nodes
- Should be able to delete a leaf node
- Should not be able to delete a branch node and separate into two tapestries
- Should be able to delete a link if the nodes have at least one other link attached to them
#### Node Content
- Should be able to add a Text node and verify text content matches on user side
- Should be able to add a Video url and length, and have video appear on user side
- Should be able to add a quiz to Video type and have the quiz appear at end of video
- Should be able to add an H5P content and verify it renders on the user side
- Should be able to add an external link node, upload content and see it render on the user side
- Should be able to add an external link node, add an external link, and see that page open inside the node
- Should be able to add a Gravity Form and see the form HTML render on the user side
#### Node Appearance
- Should show a thumbnail if a thumbnail url is passed
- Should hide node title if that option is checked
- Should hide progress bar if that option is checked
- Should hide media button if that option is checked
- Should be able to click center of node if hide media button is checked and open content
- Content should open in full screen if that option is checked
#### Node Permissions
- Should be able to specify read, write and edit access from node menu

### User side
#### Basic Interaction
- Should be able to change root node
- Should be able to move nodes around
- Should be able to click on media icon to open node in lightbox
- Should be able to close lightbox by pressing (X)
- Should be able to click center of root node to open content if media button is hidden
- Should be able to view all types of content types
- Should be able to complete a gravity form or H5P audio quiz at the end of a video
#### Node Permissions
- Should hide node and associated links if user does not have read access
- Should hide edit button if user does not have write access
- Should hide add button if user does not have add access
