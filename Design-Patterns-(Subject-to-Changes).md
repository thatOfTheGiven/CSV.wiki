# "Words"
> * Workspace
> > Space to save/load/track/make changes monitored and maintain by the VCS
> * Local
> > Current Workspace
> * Channel
> > A collaborative code base
> * Subscribe
> > Join the workspace to a channel
> * Subscription
> > Current channel the workspace is a member of
> * Subscribers
> > Workspace that have membership to a channel
> * Manager
> > Maintains and manage a channel
> * Peer
> > Another workspace typically within a channel
> * Save
> > Record and Store the current state of the workspace/file/folder/link
> * Load
> > Update workspace/file/folder/link from a store state
> * Submissions
> > Propose changes to a channel for review by Managers and Peers
> * Merge
> > Merge changes from Peers or Channel into current workspace
> * Cherry-Pick
> > Replicate change from a subscribed or un-subscribed channel into current workspace
> * Push
> > Push latest saved state to channel or peer
> * Pull
> > Pull latest state from channel or peer
> * Conflict
> > A change that differs from either a peer or a channel
> * Resolution
> > Resolving a peer conflict
# Flags
> * "-" or null
> > Current un-save state
> * \<name>\(:\<name>:...)\(\@\<channel>)
> > Unique Named of the workspace within a channel
> > > ":" is use to split up sub section name
> > > > Only need to supply enough of the name to produce a unique path Example Hello and hello, all you need to provide the first char
> > > Channel is need if going out of channel
> * -a --All 
> > All possible section can be reduce by other flags
> * -f --force
> > Assume yes
> * -q --quiet
> > Mute non prompts
> * -c --channel
> > Channel section
> * -s --subscription
> > Current subscription
> * -p --peer
> > Peer selection
# Symbol
> * (No symbol)
> > Workplace's File/Folder matches subscription
> * \*
> > Workplace's File/Folder is pointing to local change
> * \^
> > Workplace's file/folder is switch to historical or peer version
# Color
> * Black/White
> > Current version of subscription, no differences compared to peers and local workspace
> * Blue
> > Changes for file/folder in peer workspace, and whose base is latest subscription
> * grey
> > Changes for file/folder in peer workspace, and whose base is **NOT** latest subscription
> * Green
> > Change in local workspace and whose base is latest subscription
> * Yellow
> > Change in local workspace and whose base is latest **NOT** subscription
> * Orange
> > Change in local workspace, in peers, and whose base is latest subscription
> * Red
> > Change in local workspace, in peers, and whose base is **NOT** latest subscription



