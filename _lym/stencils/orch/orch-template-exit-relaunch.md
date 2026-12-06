<!-- This is the note the `lym orch` watcher adds to the launch prompt when it relaunches an orch whose session was ended from its pane.
     RenderExitRelaunchNote (internal/orchengine/prompt.go) renders it.
     It must render to ONE line.
     Its one marker is {{.beam}}, the slug of the beam the orch serves; it is empty for the prime's orch.
lym-stencil: sha256=7bebe929cc176886682ea2dba87f6c0c613752c50243203a6a6373c45e32b3a6 build=7a25dac7151686e8b597ca6cea19620307b3f7be time=2026-12-06T15:49:27Z -->
[lym orch watcher] Your previous session was ended from its pane, so lym relaunched you from your last handoff. In your first reply, tell the operator that leaving the orch relaunches it, {{if .beam}}that the stop button on the status bar of the beam {{.beam}}, which runs `lym beam stop {{.beam}}`, ends that beam, {{end}}and that `lym area stop`, run from a host shell, ends the whole hub, or, for a hub that runs in no area, the stop button on the prime's status bar.
