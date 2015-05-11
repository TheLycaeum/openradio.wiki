openradio.com/                         
On GET, a common homepage if no user logged in else user-specific homepage.
On POST, successful sign-in, the user-specific page.
Unsuccessful ones to be dealt with pop-up messages.
The common one to contain options to sign-in and links to sign up and view all the registered stations in addition to website details.
The user specific one to mainly contain links to station/channel creation, links to all stations/channels under him.

openradio.com/user/                                                                                                                                                                                             
On GET, a page to register as a user.
On POST, successful registration,take the user to user-specific homepage. 

openradio.com/stations/                
View all the registered stations with a GET.

openradio.com/station/                 
Page to create station under a user on GET, create with POST.

openradio.com/station/pk/            
View on GET, update/edit functions on PUT, deletes on DELETE.

openradio.com/channel/                 
Page to create channel under a station on GET, create with POST.

openradio.com/channel/pk/            
View on GET, update/edit functions on PUT, deletes on DELETE.
A channel's page to contain 2 links, one to view added clips and the other to view created playlists.

openradio.com/channel/clips/           
All added clips under a channel listed as links.               

openradio.com/channel/playlists/       
All created playlists under a channel listed as links.

openradio.com/clip/                    
Page to add a clip to a channel on GET, add with POST.

openradio.com/clip/pk/               
View on GET, update/edit functions on PUT, deletes on DELETE.

openradio.com/playlist/                
Page to create a playlist under a channel on GET, create with POST.

openradio.com/playlist/pk/           
View on GET, update/edit functions on PUT, deletes on DELETE.
The broadcast_right_away/schedule_to_a_later_time option will be part of addition, can change the scheduled time/ choose to broadcast right away as an update function.
