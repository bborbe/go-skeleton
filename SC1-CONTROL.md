# SC1 control — automatic mode

This file exists only to produce a `pull_request` event on a repo with **no**
`prReviewer.triggerMode` key (the default `automatic` mode).

Expected on a watcher running `v0.32.0`: a review task **is** published for this
PR within the same window in which the mention-mode fixture repo produces none.
