The project presentation is available here: [Untitled 1.pdf](https://github.com/fanfaresimulator/fanfaresimulator/files/1415913/Untitled.1.pdf) (source: http://fs.emersion.fr/protected/docs/Untitled%201.odp)

# Roadmap

## Minimum Viable Product

- [X] Basic UI (suggested: OpenGL)
  - [X] Init renderer, swap buffers
  - [X] Display falling notes
- [X] Basic network (send notes from client to server)
- [X] Client engine
  - [X] Game loop, call UI renderer
  - [X] Read keyboard events, send to network stack
  - [X] Load music sheet, send notes to UI
- [X] Server engine
  - [X] Game loop
  - [X] Receive keys from client, send to synthesizer
- [X] Synthesizer (suggested: MIDI)
- [X] Music sheet parser (suggested: MIDI)

## Planned features

- [X] Split music sheets per instrument
- [X] Bots play remaining instruments
- [ ] Broadcast client keys
- [ ] Create a new fanfare on the server, invite your buddies
- [ ] Friendlier UI

# Extra ideas

- [ ] Select keyboard layout
- [x] Let the client decide with how many keys he want to play (playing with a lot of keys is more difficult)
- [x] Real time synchronization between clients
- [ ] Noob mode: notes falling
- [ ] Mouse mode: click circles
- [ ] Clients make noise (playing from different locations)
- [ ] Grade performance, grade music sheet difficulty
- [ ] Two teams versus
- [ ] Use motherboard beeps
- [ ] _Edit this page and put your idea here_
