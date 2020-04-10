Welcome to the bus-alarm wiki!

## Deployment

Using this code requires obtaining API keys from the MBTA (https://www.mbta.com/developers/v3-api) and from Google (Google for "Google maps API key"), and then editing mbtakey.js and googkey.html respectively to put these keys into the code. Put your Google API key into an environment variable named GOOGLE_MAPS_KEY to make the makescript pick up the key and put it into the code.

The makefile uses my include utility. You can find the source code for include here: https://github.com/chhotii-alex/include-tool

This app does not require _anything_ server-side. After you run ./makescript you will have a file named mbta.html.
These are the files that need to be copied onto your server:
mbta.html
mbtakey.js
mbtafetch.js

You don't need a server, actually, since there isn't any server-side anything. If you have the 3 files listed above on your computer, you can open the file mbta.html in your browser.

## Browser compatibility

I've developed this mostly on Chrome, with some testing on Opera and Safari (Mac and iPhone). Testing on other browsers would be nice. Should work on reasonably recent (as of 2020) versions of Edge and Firefox; testing required (especially Edge). Definitely WILL NOT work on IE. IE does not support all kinds of nifty newer JavaScript and HTML features. It would be a slog to fix all the things that break on IE; and, with the end of support for Windows 7, who's using IE anymore anyway?

## Issues/ To-do's / things to think about

I should perhaps make a demo version page. This would be just like the standard mbta.html, except that the data member of transitWatchVue would not be empty but would be pre-populated with a couple of examples. 

If one is hosting on an https server, one should be able to use geolocation to find latitude and longitude, rather than defaulting to the coordinates of Park Street Station? That would be convenient for the user.

There's a lot I still don't understand about securing API keys. Unfortunately, with a no-server-side app, the API keys have to be embedded in the source code. For the Google key, I don't see how it's really and issue, because I have limited my key that's out there on a server to be restricted to that web page, and set the quotas low enough that no matter how heavily the key gets used I don't get a bill from Google. (They allow $200 worth of free service per month.) And yet... Google says not to put your key out there. I suppose the "right" way to do this would be to have something server-side that services the Google API calls. With the MBTA key, when I try to restrict the key to work on just my server, I get CORS errors. Fortunately, usage of MBTA keys is free, and upgrading the usage limit on a key is free. There's just the hazard that if someone is out to vandalize my site, they could take my key and use it enough to exhaust whatever limit I have on my key, forcing me to get a new key. That could be a hassle. So, it would be nice to figure out how to secure an MBTA key, and properly use a secured key.

Any suggestions on making the CSS more attractive/stylish/well-laid-out? 

Admittedly, my use of transitForID and transitForWidget is kind of a hack. Vue doesn't seem to handle well the "array of entities  in $data" scenario. Using a component and binding the entities to $prop doesn't work out so well when one wants to UPDATE any children of $data. (I haven't looked into the use of emit in-depth but at first glance it looks inelegant.) Any better pattern out there for DOM widgets to operate on a given transit within the v-for="transit in transits"? Vue experts, anyone?