# Protocolo
setup() => emits gameConfigured(setup)
join() => emit gameWaiting({for:#}), !remaining? emit gameLocked({werewolfs:#})
getWatchword() => after wwtimeout !pendingPeek? emit gamePolling
vote(chosen) => 
   emit gameVote({ remaining: # })
   emit wwVote { chosen: # } // true only for werewolfs
   !votesRemaining? 
      after 3s emit gameKilling { chosen: # }
      gameOver? emit gameOver(winners)
