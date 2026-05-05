FROM httpd:2.4

# Enable the proxy modules required for forwarding to Flask
RUN sed -i \
    -e 's|#LoadModule proxy_module|LoadModule proxy_module|' \
    -e 's|#LoadModule proxy_http_module|LoadModule proxy_http_module|' \
    /usr/local/apache2/conf/httpd.conf

# Copy our VirtualHost proxy config
COPY flask-app.conf /usr/local/apache2/conf/extra/flask-app.conf

# Tell Apache to load it
RUN echo "Include conf/extra/flask-app.conf" >> /usr/local/apache2/conf/httpd.conf

# Copy the frontend dashboard HTML
COPY index.html /usr/local/apache2/htdocs/index.html

EXPOSE 80