# Deploying via pythonanywhere

During CFB Risk 3.0, we had a good deal of success deploying this codebase with www.pythonanywhere.com.  We don't have any connection to the site aside from being satisfied customers, so if you've found a different/better/less-expensive way to deploy: Please let us know!  We'd love to provide multiple options for folks looking to take their orders sites live.  And as always: If you find a problem with this page, either edit it to correct/update the information, or drop an Issue to let us know what needs to be changed.

# tl;dr steps:

1. Obtain a domain name (outside the scope of this guide)
1. Create an account at www.pythonanywhere.com and pay for at least the "Hacker" level
1. Deploy and configure the site code 
1. Add a new Web App as a Flask / Python 3.10 app and point it at your deployed `flask_app.py` location
1. In the Web App Setup, turn on HTTPS

If Reddit complains about a bad redirect URI, double-check your `constants.py` file -- BASE_URL likely needs to be changed from `http` to `https`

# More detailed steps

1. Optional: Pick a domain name and register it with your registrar of choice.  
    1. Make sure your registrar can handle CNAME entries, you'll want that later
1. Create an account at www.pythonanywhere.com
1. Join the site at the "Hacker" (currently $5/month) level
1. Pick one:
    1. Create a new Console and `git clone` this repo in the shell, or
    1. Upload a release from this repo in the Files tab, then create a new Console and extract it
1. Follow the steps in this repo's README.md to configure the app
1. Back in the pythonanywhere UI, "Add a new Web App"
1. Choose either the default hostname or the custom hostname you created in step 1
1. Select the "Flask" framework
1. Select "Python 3.10" (or whatever the latest is -- as of this writing, it's 3.10)
1. Enter the location of the `flask_app.py` file in the next dialog
1. If you're using a custom domain name:
    1. Update the CNAME setting for your domain (in your registrar's interface) to use the CNAME provided in the Web App Setup tab on pythonanywhere
1. Enable "Force HTTPS"
    1. Choose "Auto-Renewing Let's Encrypt certificate"
1. Confirm that the domain name you're using (either your custom one, or `_something_.pythonanywhere.com`) is set in the `.env` file in your deployed code's root directory
1. Confirm that the protocol in the BASE_URL in constants.py is set to https

At this point -- once the CNAME entry propagates through DNS, which should take anywhere from five minutes to an hour -- you should be able to hit the site and see the default "Sign In With Reddit" button.