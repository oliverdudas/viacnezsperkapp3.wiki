# Google Managed SSL Security (https://cloud.google.com/appengine/docs/standard/python/securing-custom-domains-with-ssl)
1. open gcloud console
2. gcloud auth login
3. gcloud app domain-mappings list
4. gcloud app domain-mappings update ${yourdomain} --certificate-man
agement='AUTOMATIC' 
5. done

# Http to Https autoredirect (https://cloud.google.com/appengine/docs/standard/java/config/webxml#Security_and_Authentication)
web.xml
```
<web-app>
...
   <security-constraint>
        <web-resource-collection>
            <web-resource-name>allsecure</web-resource-name>
            <url-pattern>/*</url-pattern>
        </web-resource-collection>
        <user-data-constraint>
            <transport-guarantee>CONFIDENTIAL</transport-guarantee>
        </user-data-constraint>
    </security-constraint>
</web-app>
```
