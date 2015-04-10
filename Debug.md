The statements that are needed for debugging (via CGI) are already there - they are just commented out.

Just change the `CGI.py` a bit from

	#from werkzeug.debug import DebuggedApplication
	
	[...]
	
	def run():
		CGIHandler().run(runSentry)
		#CGIHandler().run(DebuggedApplication(app))
	
	[...]

to

	from werkzeug.debug import DebuggedAppliation
	
	[...]
	
	def run():
		#CGIHandler().run(runSentry)
		CGIHandler().run(DebuggedApplication(app))
	
	[...]

.