This is really rough, more of an initial exercise to get my general flow in writing.

##startup

    Initialize system
    initialize arduino_connect to 0
    initialize network_connect to 0
    initialize system_error to 0
	#confirm connection to arduino#
	send test command
		if test response = ok then
			set arduino_connect to 1
		else
			set system_error to 1
			
	#confirm connection to network#
               #check network interface up and connected to internet
                      if confirmed set network_connect to 1
                      else
                      set system error to 2

	##confirm access to geolocation##
	if network_connect = 1
                     check
        else
                        set system_error to 3

        #init error handling
              if system error to = 1
                       arduino error procedure
              elseif system error = 2
                       network error procedure
              elseif system_error = 3
                       geolocator error procedure
              else
                      SEND OK
#Retrieve data Process
    initialize networkListArray  to null
    initialize networkErrorFlag to null
    initialize locationLatitude to 30.6944° N 
    initialize locationLongitude to 88.0431° W
    initialize weatherStatus to null
    ## collect network information
	poll wifi adapter
	if wifi adapter has available networks
		store information to networkListArray
	else	
		set networkErrorFlag to no_info
    #send network info to MapsAPI
	if networkErrorFlag is 1 then
		set error code
		exit routine
	else
		send networkListArray to MapsAPI
			if MapsAPI_json is not error then
				relex MapsAPI_json to locationLatitude, locationLongitude
    #send location to python weather
	send  locationLatitude, locationLongitude, service info to PythonWeather
	if json_weather_data not error
		relex json_weather_data to weatherStatus
	else 
		set error code
		exit routine
    #weatherStatus logic
	if weatherStatus = sunny
		then arduino routine = sunny
	elseif weatherStatus = rain
		then arduino routine = rain
	## build for all possible statuses
    #send code to arduino
	if arduino routine = sunny
		then arduino command set = sunny
	elseif arduino routine = rainy
		then arduino command set = rainy
	##and so on..
	prepare arduino command
	submit arduino command
	error handling
    end

