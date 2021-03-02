**API**: TabPy \
**Difficulty**: ⚫⚫⚪⚪\
**Requirements**:[Heroku (Free)](https://signup.heroku.com/), [Free Developer Site](https://developer.tableau.com)\
**Co-author**:[Amir Meimand](https://www.linkedin.com/in/amirmeimand/)

In this mini-project, we will show you how to set the TabPy integration on Tableau Online and how to use it. [TabPy](https://github.com/tableau/TabPy) (the Tableau Python Server) is an Analytics Extension implementation that expands Tableau's capabilities by allowing users to execute Python scripts and saved functions via Tableau's table calculations.
For this tutorial, you are going to apply some advanced analytics techniques such as [clustering algorithms](https://en.wikipedia.org/wiki/Cluster_analysis) to group the regions with similar average temperatures over time together. 

### Deploy TabPy to your Heroku account
1. Log in to [Heroku](https://heroku.com/) with your account via a browser.
2. Go to the [TabPy repository](https://github.com/tableau/TabPy) on GitHub.
3. Click the "Deploy to Heroku" button.
4. Configure the new TabPy server by setting environment variables. Be sure to remember all the information that you are entering: App name, PASSWORD, and USERNAME.

![](https://raw.githubusercontent.com/tableau/datadev-hackathon/master/analytics-extensions/Screen%20Shot%202021-03-01%20at%209.58.31%20AM.png)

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

![](https://raw.githubusercontent.com/tableau/datadev-hackathon/master/analytics-extensions/Screen%20Shot%202021-03-01%20at%2012.32.31%20PM.png)

### Apply Affinity Propagation clustering algorithm to cluster the regions based on the similarity of average temperature 
Now that we have set up our Tableau Online Site to use the TabPy Server that we deployed on Heroku, it is time for us to use it.
1. Download the dataset [here](https://github.com/AmirMK/Clustering-Challenge/blob/main/Clustring%20Data.csv)
2. [Connect to the data](https://help.tableau.com/current/online/en-us/creator_connect.htm)
   a. [Log in](https://sso.online.tableau.com/) to your Tableau Online Developer Site.
   b. Open the Connect to the Data page. you can open this page two ways:
      Home > New > Workbook
      Explore > New > Workbook
   c. Select the tab "Files"
3. Create a map of all regions in France. Drag and drop the field "Regions" to Detail on the worksheet.
4. In this new workbook, create a new [Calculated Field](https://help.tableau.com/current/pro/desktop/en-us/calculations_calculatedfields_create.htm)
5. Use the function [**SCRIPT_INT**](https://help.tableau.com/current/pro/desktop/en-us/r_connection_manage.htm#script-functions-for-expressions)

   _Tableau can pass code to TabPy through four different functions: SCRIPT_INT, SCRIPT_REAL, SCRIPT_STR and SCRIPT_BOOL to accommodate the different return types._

6. We are now going to apply the [Affinity Propagation clustering algorithm](https://scikit-learn.org/stable/modules/clustering.html#affinity-propagation) to cluster the regions based on similarity temperature for months of the year.
You can copy/paste the script below
```
SCRIPT_INT(
"
import numpy as np
from sklearn.cluster import AffinityPropagation

X = np.column_stack([_arg1, _arg2, _arg3, _arg4, _arg5, _arg6, _arg7, _arg8, _arg9, _arg10, _arg11, _arg12])

db = AffinityPropagation().fit(X)

return db.labels_.tolist()

",SUM([April]),SUM([August]),SUM([December]),SUM([February]),SUM([January]),SUM([July]),SUM([June]),SUM([March]),SUM([May]),SUM([November]),SUM([October]),SUM([September])
)
```
7. Add the cluster as color on the map: Drag and drop the calculated field that you created at the previous step on colors. You may not see any change in the map as all regions are grouped together which is a surprise.

![](https://raw.githubusercontent.com/tableau/datadev-hackathon/master/analytics-extensions/P1.png)

8. Edit the way that your calculation is computed. Click on your calculated field that is on Colors, and select "Compute Using", and "Regions". SCRIPT_X is a table calculation and as the result, you need to adjust the dimensions. You can learn more about table calculation dimensions [here](https://www.tableau.com/about/blog/2018/8/working-external-services-tableau-tabpy-r-matlab-93351).

![](https://raw.githubusercontent.com/tableau/datadev-hackathon/master/analytics-extensions/P2.png)

### Use two other clustering algorithms to compare with the climate zones of France
In this section, we are using [OPTIC](https://scikit-learn.org/stable/modules/clustering.html#optics) and [K-mean](https://scikit-learn.org/stable/modules/clustering.html#k-means) clustering algorithms. The goal is to compare the results of the three clustering algorithms against the climate zones of France. You can find the climate zones of France [here](https://raw.githubusercontent.com/AmirMK/Clustering-Challenge/main/France%20Climate%20Zones.png).

1. Create a new calculated field.
2. Copy/Paste this script for OPTIC clustering.
```
SCRIPT_INT(
"
import numpy as np
from sklearn.cluster import OPTICS

X = np.column_stack([_arg1, _arg2, _arg3, _arg4, _arg5, _arg6, _arg7, _arg8, _arg9, _arg10, _arg11, _arg12])

db = OPTICS().fit(X)

return db.labels_.tolist()

",SUM([April]),SUM([August]),SUM([December]),SUM([February]),SUM([January]),SUM([July]),SUM([June]),SUM([March]),SUM([May]),SUM([November]),SUM([October]),SUM([September])


)
```
3. Create another calculated field for k-mean clustering. For k-mean clustering you can specify the number of clusters, we are going to set it to 5.
```
SCRIPT_INT(
"
import numpy as np
from sklearn.cluster import KMeans

X = np.column_stack([_arg1, _arg2, _arg3, _arg4, _arg5, _arg6, _arg7, _arg8, _arg9, _arg10, _arg11, _arg12])

db = KMeans(n_clusters=5).fit(X)

return db.labels_.tolist()

",SUM([April]),SUM([August]),SUM([December]),SUM([February]),SUM([January]),SUM([July]),SUM([June]),SUM([March]),SUM([May]),SUM([November]),SUM([October]),SUM([September])


)
```

4. Try the two other clustering algorithms by adding the calculation to color to see which results are closer to the actual result. 

![](https://raw.githubusercontent.com/AmirMK/Clustering-Challenge/main/France%20Climate%20Zones.png)

### Bonus: Compare the three methods
Take advantage of dynamic parameters in Tableau to be able to dynamically iterate over different clustering methods and compare it with the actual result in the same dashboard.

![](https://github.com/tableau/datadev-hackathon/blob/master/analytics-extensions/Untitled%20Project%20(1).gif?raw=true)





