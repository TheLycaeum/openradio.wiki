openradio.com/                         on GET, a common homepage if no user logged in else user-specific
                                       homepage.
                                       on POST (successful sign-in/signup), the user-specific page.
                                       Unsuccessful ones to be dealt with pop-ups

                                       (The common one to contain options to sign-in/signup and link to 
                                       view all the registered stations in addition to website details)

                                       (The user specific one to mainly contain links to station/channel                             
                                       creation, links to all stations/channels under him)

openradio.com/stations/                view all the registered stations with a GET

openradio.com/station/                 page to create station under a user on GET, create with POST
openradio.com/station/<pk>/            view on GET, update/edit functions on PUT, deletes on DELETE

openradio.com/channel/                 page to create channel under a station on GET, create with POST
openradio.com/channel/<pk>/            view on GET, update/edit functions on PUT, deletes on DELETE

                                       (a channel's page to contain 2 links, one to view added clips and
                                       the other to view created playlists)

openradio.com/channel/clips/           All added clips under a channel listed as links               
openradio.com/channel/playlists/       All created playlists under a channel listed as links

openradio.com/clip/                    page to add a clip to a channel on GET, add with POST
openradio.com/clip/<pk>/               view on GET, update/edit functions on PUT, deletes on DELETE

openradio.com/playlist/                page to create a playlist under a channel on GET, create with POST
openradio.com/playlist/<pk>/           view on GET, update/edit functions on PUT, deletes on DELETE

                                       (The broadcast_right_away/schedule_to_a_later_time option will be                        
                                       part of addition, can change the scheduled time/ choose to 
                                       broadcast right away as an update function)
