# CTFd Certificate Generator Plugin
- This certificate assists in generating certificates automatically from CTFd after a CTFD and is highly cusomizable
- Supports logging for successfully generated certs; timestamp,username,team,success
- Highly customizable
- Tested and confirmed to be working on CTFd v 3.8+

# Instructions
1. Download the plugin and copy it to your CTFd plugins directory and rename it to certificates 
![containers](Demos/image-1.png)
2. Have you certificate template as a png and have it on this folder with the name *cert.png*
3. Under routes.py, you will find multiple adjustable options which you will adjust as needed; ie
- Font size, font path, logging dir, etc. 
4. **Y_POSITION** indicates the position where the text will appear. Depending on your certificate template, this position will need to be adjusted until text is dispalayed correctly on it
- If using CTFd through docker, ensure to mount the logging directory as a volume. Below can help:
```docker-compose
    volumes:
      - ./cert_logs:/var/log/certificates
```
5. Create a CTFd Page from the admin panel
![Creating a new page](Demos/image.png)
6. On the newly created page, Create a button or link and save it. Customize to your preference and make sure it sends a GET request to:
```text
/certificates/download
```
7. Restart CTFd and test plugin works.
![downloading](Demos/image-2.png)

Hope you enjoy
Thank you! :)


