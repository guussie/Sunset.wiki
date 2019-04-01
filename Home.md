**How to retrieve sunset time from the web.**

This Wiki describes how to retrieve sunset time from the web and publish this time in a variable.

We are going to use the API from [Sunrise-Sunset.org](www.sunrise-sunset.org) 

The IP address of this web site was found with [www.site24x7.com](www.site24x7.com): 45.33.59.78. We will need this when we are going to use the TCPClient method. However, we will use the WebHooks method for the time being.

We also need the Latitude and Longitude data, this can be found with [www.latlong.net](www.latlong.net)

In our case this was (Brussels):

Latitude: 50.850346
Longitude  4.351721

In setup(), add this:

    Particle.subscribe("hook-response/sunset", myHandler3, MY_DEVICES);

The handler looks like this:

    void myHandler3(const char *event, const char *data) {
        String s1 = data;
        int index1 = s1.indexOf("sunset");
        sunsettime = s1.substring(index1+9, index1+13);
        Particle.publish("Sunset time", sunsettime, PRIVATE);                // this is the actual sunset time
    }

Create a webhook as follows:

    name: "sunset"
    URL: https://api.sunrise-sunset.org/json?
    Request type: GET
    Specify the correct device

Advanced settings, custom:

    lat      50.850346
    lng      4.351721
    date     today

This setup will return all the data, but we only want the sunset time. So we need to extract that information, as can be seen in the Handler.

The time we retrieve is UCT, but we need CET for Brussels.

