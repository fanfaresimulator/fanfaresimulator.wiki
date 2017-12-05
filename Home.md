The project presentation is available here: [Untitled 1.pdf](https://github.com/fanfaresimulator/fanfaresimulator/files/1415913/Untitled.1.pdf) (source: http://fs.emersion.fr/protected/docs/Untitled%201.odp)

# Roadmap

## Minimum Viable Product

- [ ] Basic UI (suggested: OpenGL)
  - [ ] Init renderer, swap buffers
  - [ ] Display falling notes
- [ ] Basic network (send notes from client to server)
- [ ] Client engine
  - [ ] Game loop, call UI renderer
  - [ ] Read keyboard events, send to network stack
  - [ ] Load music sheet, send notes to UI
- [ ] Server engine
  - [ ] Game loop
  - [ ] Receive keys from client, send to synthesizer
- [ ] Synthesizer (suggested: MIDI)
- [ ] Music sheet parser (suggested: MIDI)

## Planned features

- [ ] Split music sheets per instrument
- [ ] Bots play remaining instruments
- [ ] Broadcast client keys
- [ ] Create a new fanfare on the server, invite your buddies
- [ ] Friendlier UI

# Extra ideas

* Select keyboard layout
* Let the client decide with how many keys he want to play (playing with a lot of keys is more difficult)
* Real time synchronization between clients
* Noob mode: notes falling
* Mouse mode: click circles
* Clients make noise (playing from different locations)
* Grade performance, grade music sheet difficulty
* Two teams versus
* Use motherboard beeps
* _Edit this page and put your idea here_
