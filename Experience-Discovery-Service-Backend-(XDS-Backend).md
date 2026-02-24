## About 

The Experience Discovery Service (XDS) is the administration and configuration backend to the human-facing XDS application, enabling an Experience Consumer or Experience Facilitator to quickly locate a pertinent learning experience metadata record that has been indexed by the Experience Index Service (XIS). Because the XDS is a separate application, it can be deployed in a separate environment from the XIS. It can even be configured to point to a different XIS and Experience Search engine (XSE) as needed. In addition, multiple XDS applications can be deployed and point to the same XIS, allowing for excellent installation and configuration flexibility.

## [XDS-Backend](Experience-Discovery-Service-Backend-(XDS-Backend))

### Installation

[VIDEO TUTORIAL: Configuring Python for OpenLXP Discovery Service Backend](videos/186240161-ae51a16b-4d91-4609-a239-06782354a4cf.mp4)
<video controls src="videos/186240161-ae51a16b-4d91-4609-a239-06782354a4cf.mp4" title="VIDEO TUTORIAL: Configuring Python for OpenLXP Discovery Service Backend"></video>

1. Clone the Github repository:

    https://github.com/adlnet/ecc-openlxp-xds

2. Open terminal at the root directory of the project.
    
    example: ~/PycharmProjects/openlxp-xds 

3. Run command to install all the requirements from requirements.txt 
    
    docker-compose build .

4. Once the installation and build are done, run the below command to start the server.
    
    docker-compose up

5. Once the server is up, go to the admin page:
    
    http://localhost:8100/admin (replace localhost with server IP)


### Configuration

1. On the Admin page, log in with the admin credentials 


2. `Add xds configuration`: Configure Experience Discovery Service (XDS):
    
    `Default user group`: Select a group for new users to be assigned to automatically.

    `Target xis metadata api`: Metadata API Endpoint to connect to on an XIS instance.

    `Target xse host`: Hostname and port of XSE instance to use.

    `Target xse index`: Index of data to use on XSE instance.


3. `Add xdsui configuration`: Configure Experience Discovery Service - User Interface (XDS-UI): 

    `Search results per page`: Number of results that should be displayed on a search page on the UI.

    `Xds configuration`: Select the XDS Configuration to use.

    `Course img fallback`: Image to use if no image is supplied in the experience


4. `Add Course information mappings`: Configure Course Information Mapping:
    
    `Course title`: The mapping of the field to use as a title within XSE.

    `Course description`: The mapping of the field to use as a description within XSE.

    `Course url`: The mapping of the field to use as a URL within XSE.

    `Course code`: The mapping of the field to use as a code within XSE.

    `Course startDate`: The mapping of the field to use as a start date within XSE.

    `Course endDate`: The mapping of the field to use as an end date within XSE.

    `Course provider`: The mapping of the field to use as a provider within XSE.

    `Course instructor`: The mapping of the field to use as an instructor within XSE.

    `Course deliveryMode`: The mapping of the field to use as a delivery mode within XSE.

    `Course thumbnail`: The mapping of the field to retrieve a thumbnail from within XSE.


5. `Add course spotlight`: Configure Spotlight Courses in XDS-UI:

    `Course id`: The ID of the course to add.

    `Active`: Whether this course should be shown in the Spotlight Courses section.


6. `Add search filter`: Configure Search Filters in XDS-UI:

    `Display name`: The name to use to label the filter in the UI.

    `Field name`: The name of the field in ElasticSearch.

    `Xds ui configuration`: Select the XDS UI Configuration to use.

    `Filter type`: The type of filter to use.

    `Active`: Whether this filter should be shown in the search results page.


7.  Additional configuration settings for XDS and subcomponents (such as Authentication or Notifications) can be found on in the XDS Backend GitHub repository.
