FROM geonetwork:3.12.12-postgres

# Greek translations are added here
COPY catalog/locales/el* /usr/local/tomcat/webapps/geonetwork/catalog/locales/
COPY catalog/js/CatController.js /usr/local/tomcat/webapps/geonetwork/catalog/js/

# Default map background change to remove OSM
# COPY catalog/views/default/config.js /usr/local/tomcat/webapps/geonetwork/catalog/views/default/