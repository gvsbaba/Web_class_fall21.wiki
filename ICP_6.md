# In class programming assignment -6

On this wiki page, the angular framework was studied in order to develop an application that would aid in the discovery of a good recipe as well as the location of a restaurant. In this job, I utilized the two APIs to obtain information on food recipes and restaurant locations. The initial step was to obtain the Foursquare API data in order to extract restaurant locations, and then to utilize the Edamam API to obtain the recipes. Because this is dynamic web development, we used the angular framework's many modules to do it.

Welcome to Recipe finder in favourite restaurants: 

To create this dynamic webpage we have used two API's

They are:

[Four-sqauare API](https://docs.foursquare.com/docs/places-api-getting-started)

[EDAMAM API](https://developer.edamam.com/edamam-docs-recipe-api?gclid=CjwKCAjwqeWKBhBFEiwABo_XBvtHA5o-a7e4Pbx33_j9-rD_8zoMOWcS_U-VQdoG-5S9jd8fXb0TVRoC5iMQAvD_BwE)

## Home page of the web application

An HTML page was developed with all of the assignment's needed tags and objectives. The screenshots of the page are provided below.

This is the final version of the webpage, and it was created in HTML using the code below.

Homepage:

![](https://github.com/gvsbaba/Web_class_fall21/blob/main/ICP6/Documentation/output_homepg.JPG)

The below images shows the favourite recipe places and suggested some sites to make the same things.

![](https://github.com/gvsbaba/Web_class_fall21/blob/main/ICP6/Documentation/search_recipe.JPG)

Four square API:

The Foursquare Places API gives users access to a variety of location-based experiences, including information about venues, users, photographs, and check-ins. The API provides geo-tagging, real-time access to places, and Snap-to-Place, which assigns people to specified locations. Developers may also use Foursquare to create audience subgroups for analysis and evaluation. The desired answer format is JSON.

Edamam API:

The Edamam B2B API may be used by submitting HTTPS queries to the following URLs. The base URL is https://api.edamam.com, and the complete URL is obtained by adding the request's path to it, for example, https://api.edamam.com/api/recipes/v2.

You can use our Recipe Search API to search through millions of web recipes and integrate the results into your mobile or web apps and also Edamam servers support gzip compression for regular HTTP. Compression reduces the size of the answer, allowing for faster data transport.

Angular JSON:

The data that renders into the template is handled by components. Having external services to call on can make this job easier. Encapsulating unnecessary is also much easier to keep up with. We can easily mention about this code using the some Use cases and Injectors as mentioned.

Console logs and API Requests are the two things common across most applications. Having services to handle these operations will reduce component complexity.

Code snippets:

## Angular JSON:

![](https://github.com/gvsbaba/Web_class_fall21/blob/main/ICP6/Documentation/angular_json_file.JPG)

## search recipie:

Below is the component.specs.ts file and component.ts file:

![](https://github.com/gvsbaba/Web_class_fall21/blob/main/ICP6/Documentation/search_recipe_comp_spec_ts.JPG)

![](https://github.com/gvsbaba/Web_class_fall21/blob/main/ICP6/Documentation/search_recipe_comp_ts.JPG)

Application snippet:

![](https://github.com/gvsbaba/Web_class_fall21/blob/main/ICP6/Documentation/app_comp_css.JPG)


