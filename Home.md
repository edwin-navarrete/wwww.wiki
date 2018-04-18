# Protocolo
`
>  setup() => emits gameConfigured(setup)<br>
>  join() => emit gameWaiting({for:#}), !remaining? emit gameLocked({werewolfs:#})<br>
>  getWatchword() => after wwtimeout !pendingPeek? emit gamePolling<br>
>  vote(chosen) => <br>
> >    emit gameVote({ remaining: # }) <br>
> >    emit wwVote { chosen: # } // truth only for werewolfs <br>
> >    !votesRemaining? <br>
> > >       after 3s emit gameKilling { chosen: # }<br>
> > >       gameOver? emit gameOver(winners)
`
