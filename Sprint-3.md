# Summary for sprint 3

## Antoine
One sprint after the other. I tried to found a way to directly use the EPFL map in the app. Such to not have to draw each zone by hand. This didn't work. I then tried to export the buildings as a KML file from geoportail.epfl.ch but there is no way. And I later found that KML layers are not interactable and there is no way to detect wheteher the user is in one or not. So as a last resort, I've spent a couple dozen of hours to redraw the map by hand and trying to have the DB editor not crash #notFun. Also, I wrote a script to help automatise this process but it corrupted the DB, so it actually did less good than expected, and wasted precious time.

## Benjamin
I had a lot of problems this sprint. Firstly, I had to fix Google One tap which was not working and it was really a headache. Secondly, Hilt. Hilt was really really difficult to get and honestly I was not able to figure out in what Hilt was useful. After hours of search and multiple discussions with my coworkers and the coaches, we finally decided not to use Hilt, because it was making the things more complicated for a little pro.

After that, since Hilt did not work, I helped Elija on the Firebase emulator. It tooks a lot of time but the problems I had were mostly either my bad comprehension of the documentation or the bad documentation.

I changed the authentication process to be testable/more manual.

Setup the emulator on Cirrus took me really really a lot of time but finally, I figured out that it was really really simple.
I then added tests on the AuthenticationActivity. That was ok and quite fun.

In conclusion, I did a lot of things but I have the impression that it did not changed as much as I would. But the test coverage of the AuthenticationActivity is quite satisfying.



## David (Scrum Master)

Sadly, this sprint didn't go as smoothly as I had hoped. The time too build and run tests took way more time then I anticipated and all of this to make tests that are mostly not very reliable. I legitimately didn't took the proper time to do my tasks, even though in the end I still have done everything I was asked to do.
Being a scrum master was not so hard as we all had quite orthogonal tasks to do and could easily work in parallel. This lead to some "isolation" of knowledge that I tried as best as I could to mitigate by letting everyone explain in depth what and how they were approaching their tasks.

## Raphaël
The first week I managed to (finally) understand how to use an application context to inject a single instance of the firebase database and use it for testing with the emulator. The draft PR was not directly merged to main but was integrated to another refactor branch of Benjamin. I also added a wiki page to share and avoid forgetting what I had learned. The second week I focused on setting up cloud functions that we need for the back-end. Upgrading nodejs on my laptop was an expected adventure but still took a bit longer than what I had thought. After having to learn some other unexpected workaround (that I detailed in another wiki page) I managed to deploy a simple function logging something at the 15th minute every hours. I didn't had the time to setup the actual zone ownership function (another task), I should have added more margin to my time estimations.

## Elija

This sprint, I got absolutely destroyed by my external workload. What didn't help is that I totally underestimated the scope of my task, which required me to lay most of the groundwork for future implementations, and as such, a lot of time was sunk into careful consideration of circumstances and planning. The hours spent were worth it however, as I was able to implement one of the core features of the app, find solutions to a lot of the questions raised during the architectural planning, and raise the quality of our code by a large margin.

As for teamwork, I gladly accepted Benjamin's help for my remaining task, which would have been impossible for me to achieve on my own due to my time constraints. I believe the good communication in our group largely contributed to the results I achieved this sprint, especially for the planning phase, and now that most of the unknowns have been defined, things should go more smoothly during the next sprint for me.

## Overall team
As a team, we can say that this sprint is overall satisfying as everyone was able to complete their tasks and that the end result feels more and more like a playable app. The team spirit is still very high about this project even if we encountered some bothersome external problems that we had to deal with but none that we couldn't manage.

