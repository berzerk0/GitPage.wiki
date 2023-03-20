# Automatically Fetching and Analyzing Token Values in Burp Suite
_I originally published this in a company-only internal blog post on 24 May 2019. It's not sensitive (nor particularly exciting), however, and by the date of publication may be pretty outdated. Wow, this was back in the light mode Burp Suite days before my eyeballs singed at the sight of bright pixels._

## Background

As a mitigating measure against attacks like Cross-Site Request forgery and brute forcing, web applications often deploy verification tokens in hidden fields. These tokens are hardly ever noticed if the application is used as intended, but they can frustrate an attacker’s (or a pentester’s) efforts to find vulnerabilities.

On a recent engagement, I encountered a login page that implemented a hidden field containing a CSRF token that was submitted with every POST request. Whenever the page loaded, it randomly generated a fresh value which was validated server-side on all login attempts. As the end of the testing window ended, I wanted to test the application’s account lockout functionalities and manually tried a handful of bogus passwords to see how the application reacted. After about 5 attempts, I had received no warnings about an impending lockout, and decided it was time to automate
my efforts. 

However, this hidden CSRF token was standing in my way. I wanted to take a login request, and send as many copies of it as it took to go through a wordlist, but I was getting token errors. How could I be certain that my login attempts were even making it to the server if I was continuously being reprimanded for being 401 unauthorized to make the request? Just like the Chuck E. Cheese days of my childhood, I needed to get my hands on those tokens.

There were two ways of going about this:
1.  Reverse-engineering the token generation process. This required the process to be deterministic, which was unlikely.
2.  Obtaining token values automatically before each request is sent.

Luckily, Burp Suite contains functionality that performs option #2 quite well. We can set it up to gather and then insert
these tokens into any request made by one of its tools.

I found that configuring this feature was a bit tricky, so I’ve documented it here. To demonstrate, I created a simple
ASP.NET web application consisting of a login page and a user database. Like the application I saw on that engagement, it implements a hidden, ever-changing parameter with a value that must be submitted on every request.

Let's get into it.

## Meet the Login Page

![](https://raw.githubusercontent.com/berzerk0/GitPage/gh-pages/images/automatically-fetching-and-analyzing-token-values-in-burp-suite/1-loginpage.png)

The username of _admin_ was auto-populated when the page loaded, so let’s start out with the classic _admin : password_.

![](https://raw.githubusercontent.com/berzerk0/GitPage/gh-pages/images/automatically-fetching-and-analyzing-token-values-in-burp-suite/2-adminadmin.png)

It would have been an awfully short blog post if that had worked. We send the previous request to the Repeater, and try again

![](https://raw.githubusercontent.com/berzerk0/GitPage/gh-pages/images/automatically-fetching-and-analyzing-token-values-in-burp-suite/3-invalidtokenerror.png)

_In this instance, we can disregard ASP.NET’s VIEWSTATE… parameters. They did not have an effect on this process._

By using the repeater, we just sent a request that was identical to the first except for the _passwordBox_ parameter. Instead of seeing an error message of Invalid Credentials on _Login.aspx_, we’ve been redirected to _TokenError.aspx_ and get a message stating "Invalid Token."

If we are going to brute force the passwords, we’re going to need the correct _tokenField_ value before making every request. Burp Suite’s macro features can help us.

## Configuring Our Session Macro

Under the **Project Options** tab, select **Sessions**. Scroll down to the **Macros** section, and click **Add**.

![](https://raw.githubusercontent.com/berzerk0/GitPage/gh-pages/images/automatically-fetching-and-analyzing-token-values-in-burp-suite/4-projectoptions.png)

Presented with your request history, we’ll select our initial GET request. This request will be repeated whenever the macro executes, so although we get a new token value after a POST request, we’ll choose GET to prevent sending extra login requests.

![](https://raw.githubusercontent.com/berzerk0/GitPage/gh-pages/images/automatically-fetching-and-analyzing-token-values-in-burp-suite/5-selectget-1024x596.png)

The Macro Editor window will open. We’ll name our macro _fetchToken_ and click the **Configure Item** button.

![](https://raw.githubusercontent.com/berzerk0/GitPage/gh-pages/images/automatically-fetching-and-analyzing-token-values-in-burp-suite/6-fetchToken.png)

Uncheck the cookie handling boxes, then press Add in the Customer Parameters in Response section.

![](https://raw.githubusercontent.com/berzerk0/GitPage/gh-pages/images/automatically-fetching-and-analyzing-token-values-in-burp-suite/5pt5-configureMacroItem.png)

We want to pluck out the _tokenField_ value, and can do so by highlighting it. To keep all our values in line, I’ve always set the _Parameter name_ to the exact name of the parameter in the request.

![](https://raw.githubusercontent.com/berzerk0/GitPage/gh-pages/images/automatically-fetching-and-analyzing-token-values-in-burp-suite/7-defineCustomParameters.png)

Once you’ve selected the proper section, click OK on the Configure Macro Item and Macro Editor pages.

There is a _Test Macro_ option on the Macro Editor page, which may do something (I find to be) counter-intuitive, since it has not shown evidence that my macro is working any time I’ve attempted this process. If you run _Test Macro_ and do not see your parameters under _Derived Parameters_, it does not mean your macro has failed to work. We can simply keep moving forward.

![](https://raw.githubusercontent.com/berzerk0/GitPage/gh-pages/images/automatically-fetching-and-analyzing-token-values-in-burp-suite/8-macrotester.png)

After pressing OK on all the macro setup windows, you’ll be back on the **Project Options – Session** tab. Scroll to the top and click **Add** under _Session Handling Rules_. I unchecked _Use cookies from Burp’s cookie jar_, but you may wish to keep this option enabled.

![](https://raw.githubusercontent.com/berzerk0/GitPage/gh-pages/images/automatically-fetching-and-analyzing-token-values-in-burp-suite/9-nowAddRule.png)

Give your rule a name, like _insertLoginToken_,  press **Add** under **Rule Actions** and select **Run a Macro** from the drop-down menu.

![](https://raw.githubusercontent.com/berzerk0/GitPage/gh-pages/images/automatically-fetching-and-analyzing-token-values-in-burp-suite/10-nowAddRuleAction.png)

Choose our _fetchToken_ macro, select the radio button marked _Update only the following parameters_, and press **Edit**.
![](https://raw.githubusercontent.com/berzerk0/GitPage/gh-pages/images/automatically-fetching-and-analyzing-token-values-in-burp-suite/11-nowAddParameters.png)

Enter the name of our parameter, _tokenField,_ hit **Add**, then close the _Edit List_ window.

![](https://raw.githubusercontent.com/berzerk0/GitPage/gh-pages/images/automatically-fetching-and-analyzing-token-values-in-burp-suite/12-parameterAdded.png)

Since our macro does not affect cookies, uncheck the tickbox labeled _Update current request with cookies from session handling cookie jar_ and then press OK.

![](https://raw.githubusercontent.com/berzerk0/GitPage/gh-pages/images/automatically-fetching-and-analyzing-token-values-in-burp-suite/13-actionEditor.png)

You should be back in the _Session Handling Rule Editor_ window. Select the Scope tab. Burp provides very granular control over the rule’s scope.

In this case, we only want the boxes marked _Intruder_ and __Repeater__ checked in the __Tools Scope__ section. Depending on your use case, you may want other tools to use macros as well, but we won’t need that here.

Under __URL Scope__ we’re going to choose Use Suite scope to apply the macro to the scope defined as our “Target,” which in this case, is our one page application. (Two pages, if we count the error page.) Press OK, and our token grabber will be ready for action.

![](https://raw.githubusercontent.com/berzerk0/GitPage/gh-pages/images/automatically-fetching-and-analyzing-token-values-in-burp-suite/14-macroScope.png)

## Token Grabbing in Action
We now return to our repeater tab and re-submit the exact same request that gave us an _Invalid Token_ error. This time however, our _tokenField_ parameter’s value is automatically updated by the macro, and we don’t see the __Invalid Token__ error!

![](https://raw.githubusercontent.com/berzerk0/GitPage/gh-pages/images/automatically-fetching-and-analyzing-token-values-in-burp-suite/15-theMacroWorks.png)

Since we set the macro to work with the Intruder tool, we can now brute force logins without running into token errors. We’ll send a login request to the intruder, and ensure that we are only targeting the __passwordBox__ input.

![](https://raw.githubusercontent.com/berzerk0/GitPage/gh-pages/images/automatically-fetching-and-analyzing-token-values-in-burp-suite/16-intruderField.png)

Visit the **Payloads **tab, and load up your wordlist of choice. For this demo, we’ve used a slice of __rockyou.txt.__

![](https://raw.githubusercontent.com/berzerk0/GitPage/gh-pages/images/automatically-fetching-and-analyzing-token-values-in-burp-suite/17-payloads.png)

Under the **Options** tab, enter “Invalid Credentials” into the _Grep – Match _section. This allows us to easily weed out failed login attempts. Depending on the use case, you may wish to filter Intruder responses in other ways.

![](https://raw.githubusercontent.com/berzerk0/GitPage/gh-pages/images/automatically-fetching-and-analyzing-token-values-in-burp-suite/18-grepmatch.png)

Our intruder is unleashed, and we launch a brute force attack. We sort by the “Invalid Credentials” column, so any valid passwords rise to the top of the list.

![](https://raw.githubusercontent.com/berzerk0/GitPage/gh-pages/images/automatically-fetching-and-analyzing-token-values-in-burp-suite/19-passwordbruteforced.png)

We’ve got it! Password acquired.

![](https://raw.githubusercontent.com/berzerk0/GitPage/gh-pages/images/automatically-fetching-and-analyzing-token-values-in-burp-suite/20-welcomeadmin.png)

## Analyzing Values with Burp Sequencer
Our macro is good at obtaining tokens, but it can’t help us predict them. In order to begin that process, we’ll need to obtain and analyze a large sample of tokens to see if they are in any way deterministic.

Burp’s Sequencer tool is designed to do just that. We are going to use it on our application’s token values to try and figure out how they are generated. Before using sequencer on a parameter, make sure that it is not affected by any Session handling rules or macros. We need a clean dataset.

To start, we’ll send a GET request to the sequencer. We’re going to be sending hundreds of requests, and want to minimize server response time by not POSTing it any data.

We’ll visit the **Sequencer** tab from the top menu, and select the _tokenField_ option. The Sequencer includes options to alter requests and process the data it recieves, but we can keep it simple here and simply press **Start Live Capture**.

![](https://raw.githubusercontent.com/berzerk0/GitPage/gh-pages/images/automatically-fetching-and-analyzing-token-values-in-burp-suite/21-sequencer1.png)

In this instance, we only need a small number of requests to make conclusions. For this demo, I set the application to generate these tokens by encoding the server time in Base64. They are surely not random. As such, the Sequencer will have no trouble determining that the values are not randomly generated.

![](https://raw.githubusercontent.com/berzerk0/GitPage/gh-pages/images/automatically-fetching-and-analyzing-token-values-in-burp-suite/22-sequencerRunning.png)

When we feel like we’ve captured enough requests, we pause the tool and click **Analyze now**.

![](https://raw.githubusercontent.com/berzerk0/GitPage/gh-pages/images/automatically-fetching-and-analyzing-token-values-in-burp-suite/23-zeroBits.png)

_The overall quality of randomness within the sample is estimated to be: extremely poor. … the amount of effective entropy is estimated to be: 0 bits._

Let’s copy some of our tokens into Burp Decoder – I have a hunch we’ll be able to make sense of them.

![](https://raw.githubusercontent.com/berzerk0/GitPage/gh-pages/images/automatically-fetching-and-analyzing-token-values-in-burp-suite/24-thetime.png)

While it’s not always this simple, we now have enough evidence to re-create the token generation process. This, theoretically, allows for an attack where pre-calculated cookie values are used against the application’s token verification checks.

# Thanks for reading!