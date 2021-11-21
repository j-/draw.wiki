- [x] Pointer down and first pointer move events always have the same coordinates
  - **False**, first move event is likely not equal to pointer down coordinates
  - See [mouse and pointer move study][mpms]
- [x] Pointer up and last pointer move events always have the same coordinates
  - **True**, pointer up will always have the same coordinates as last move event
  - See [mouse and pointer move study][mpms]
- [ ] Consecutive pointer move events can fire with the same coordinates
- [ ] Pointer move event coordinates are always found in coalesced events
- [ ] Pointer events, touch events, and touch events always have the same coordinates
- [ ] Pointer events are only coalesced when using a mouse (i.e. not touch or trackpad)
- [ ] Pointer events are only coalesced in Chrome

[mpms]: https://jw0bg.csb.app/