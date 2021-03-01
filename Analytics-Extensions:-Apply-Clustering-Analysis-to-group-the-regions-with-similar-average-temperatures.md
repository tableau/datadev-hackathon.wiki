**API**: TabPy \
**Difficulty**: ⚫⚫⚪⚪\
**Requirements**:[Heroku (Free)](https://signup.heroku.com/), [Free Developer Site](https://developer.tableau.com)

In this mini-project, we will show you how to set the TabPy integration on Tableau Online and how to use it. [TabPy](https://github.com/tableau/TabPy) (the Tableau Python Server) is an Analytics Extension implementation that expands Tableau's capabilities by allowing users to execute Python scripts and saved functions via Tableau's table calculations.
For this tutorial, you are going to apply some advanced analytics techniques such as [clustering algorithms](https://en.wikipedia.org/wiki/Cluster_analysis) to group the regions with similar average temperatures over time together. 

### Deploy TabPy to your Heroku account
1. Log in to [Heroku](https://heroku.com/) with your account via a browser.
2. Go to the [TabPy repository](https://github.com/tableau/TabPy) on GitHub.
3. Click the "Deploy to Heroku" button.
4. Configure the new TabPy server by setting environment variables. Be sure to remember all the information that you are entering: App name, PASSWORD, and USERNAME.

Insert Image here

### Configure Tableau Online
All the instructions can be found [here](https://help.tableau.com/current/online/en-gb/config_r_tabpy_tol.htm)
1. [Log in](https://sso.online.tableau.com/) to your Tableau Online Developer Site.
2. Go to Settings > Extensions.
3. On the Settings page, click the Extensions tab and then scroll to Analytics Extensions.
4. Select "Enable analytics extensions for site" (uncheck by default).
5. Click Create new connection.
6. Select "TabPy" for connection type
7. In Analytics Extension Connection, enter the configuration settings for your analytics service:

Setting | Current Value
--- | ---
Connection Name | `[insert-your-connection-name]`
Require SSL | `Check`
Hostname | `[insert-your-app-name].heroku.com`
Port | `443`
Sign in with username and password | `Check`
Username | `[insert-your-USERNAME]`
Password | `[insert-your-PASSWORD]`

8. Click Save

Insert Image here



