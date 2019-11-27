# Test Checklist

Please copy this checklist format and check things off as you perform tests. Whenever you add a feature, add the appropriate test(s) to the checklist.

## Basic Tests

### Operations

- [ ] Should add root node

  * (BUG) My bug that I see when I try to perform the above test

- [ ] Should add child node
- [ ] Should add multiple child nodes
- [ ] Should be draggable
- [ ] Should edit a node
- [ ] Should delete a node
- [ ] Should expand child node when clicked
- [ ] Should shrink child node when parent node is clicked
- [ ] Should open node modal when edit button is clicked
- [ ] Should open lightbox when play button is clicked

### Appearance

- [ ] Should add a thumbnail if a thumbnail url is passed
- [ ] Should hide node title/progress bar/media button if their respective inputs are checked

### Permissions

- [ ] Should hide node and associated links if user does not have read access
- [ ] Should hide edit button if user does not have write access
- [ ] Should hide add button if user does not have add access

## Branch Specific Tests

- [ ] My branch specific test
- [ ] My other branch specific test
