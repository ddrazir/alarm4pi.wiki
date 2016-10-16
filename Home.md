This is the repository of Alarm4Pi source code, a project to convert a RaspBerry Pi into an alarm system.

# Hardware requirements
* Raspberry Pi
* Raspberry Cam
* Relay switch module
* PIR sensor

# Software requirement
* Raspbian
* libminiupnpc-dev
* mjpg-streamer-code-182

# Install instructions

## mjpg-streamer
unzip mjpg-streamer-code-182.zip  
cd mjpg-streamer-code-182/  
cd mjpg-streamer  
make mjpg_streamer input_file.so output_http.so  
sudo cp mjpg_streamer /usr/local/bin/  
sudo cp output_http.so input_file.so /usr/local/lib/  
sudo cp -R www /usr/local/www  
