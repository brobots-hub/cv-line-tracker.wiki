## Phase 1 - basics
- [x] hardware chassis
- [x] deploy script
- [x] control motors via python

## Phase 2
- [x] basic line track detection
- [x] HTTP API server
- [x] camera streaming
  - [ ] `uv4l` should work after reboot (@danbst)
  - [ ] initial deploy (@danbst)
- [ ] manual remote controller
  - [ ] paint controls over video
- [ ] test videos
  - [ ] get paper (10-12 A1 pieces)
  - [ ] get black paint and brush
  - [ ] paint track
  - [ ] make shots:
    - [ ] straight line
    - [ ] going to turn left
    - [ ] going to turn right (may be mirror from previous)
    - [ ] crossing
    - [ ] two parallel lines
- [ ] deploy server to machine
  - [ ] should work after reboot
  - [ ] `rsync && ssh pi restart server && ssh pi tail -f /var/log/raspberry`
- [ ] `POST /api/v1/track_line?control=on/off`
- [ ] automatic remote controller
  - [ ] paint controller decisions

## Phase 3
- tuning