
Add this:

`import winsound`

`frequency = 2500  # Set Frequency To 2500 Hertz`

`duration = 5000  # Set Duration To 1000 ms == 1 second`

and update this if statement:

  # Play the sound if phone is available.
        if stock_available:
            print("\n{}".format(crayons.green("Current Status - Stock is Available")))
            winsound.Beep(frequency,duration) //makes beeping sound based on frequency and duration
            winsound.PlaySound("SystemExit", winsound.SND_ALIAS) //extra noise
            winsound.PlaySound("SystemExit", winsound.SND_ALIAS)
            winsound.PlaySound("SystemExit", winsound.SND_ALIAS)
	    #os.system('say "Device Available!"') // delete, this is for mac