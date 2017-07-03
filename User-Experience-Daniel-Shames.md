I didn't know exactly what was the project about so I started with reading the README file.
I continued to the User Manual in the wiki.

Installation

I downloaded the jar file and opened him:

[![p1.jpg](https://s22.postimg.org/4mqzs4dip/image.jpg)](https://postimg.org/image/ewterd3e5/)

Then I clicked on User Mode -> User Information.
I registered successfully. I noticed there wasn't a validation check for the phone number/Id (0 is also a valid phone number) and Id can also be 1 character long.

[![p2.jpg](https://s24.postimg.org/3xdm8mpjp/image.jpg)](https://postimg.org/image/vxhpswt01/)

I added an emergency contact and saved, then I tried to add a blank contact and got the exception:

[![p3.jpg](https://s10.postimg.org/owjmivv6h/image.jpg)](https://postimg.org/image/xrkgtejyt/)

I reopened the program and noticed that the first emergency contact I successfully saved wasn't shown in my contacts.

[![p4.jpg](https://s8.postimg.org/5b00l29n9/image.jpg)](https://postimg.org/image/qxf12387l/)

I opened an issue to report the bugs:
https://github.com/TechnionYP5777/Smartcity-Smarthouse/issues/235

Then I went to the dashboard tab and tried adding blank widgets and got an exception:

[![p5.jpg](https://s16.postimg.org/x4gn4xnat/image.jpg)](https://postimg.org/image/54cjknju9/)

I opened an issue to report the bugs:
https://github.com/TechnionYP5777/Smartcity-Smarthouse/issues/238

Now, I really wanted to add a widget but it wasn't clear how to fill the fields:
What is "Widget Ti..."? I think you should have added some kind of a guide for the first use or something..

[![p6.jpg](https://s3.postimg.org/ja46cvub7/image.jpg)](https://postimg.org/image/sunszrjn3/)

Then I went to the sensors tab, added few rooms but the sensors were empty and I didn't get how to add them:

[![p7.jpg](https://s16.postimg.org/xefild9c5/image.jpg)](https://postimg.org/image/3mig66mip/)

**Started our second day**, there are many changes in wiki and the installation instructions. Reading them..

I download the jar: ApplicationsIncludedHouse-1.01-jar-with-dependencies.jar
and opened it:

[![p8.jpg](https://s9.postimg.org/6432kafzz/image.jpg)](https://postimg.org/image/vzmt3hhtn/)

My details from yesterday were gone so I created a new user and added a contact user:

[![p9.jpg](https://s10.postimg.org/l7ta1g74p/image.jpg)](https://postimg.org/image/4k1ryycd1/)

Now I went to the Sensors tab. I added rooms and put some random sensor in each room:

[![p10.jpg](https://s15.postimg.org/oxxik2h3f/p10.jpg)](https://postimg.org/image/4dsoll1c7/)

Now I'm try to guess how am I going to stimulate an event..

Trying to send iSoS message to maybe make an event:

[![p11.jpg](https://s11.postimg.org/oif2r90eb/p11.jpg)](https://postimg.org/image/ng4w8phkv/)

I sent the the message and nothing happened, I expected some kind of a notification..

