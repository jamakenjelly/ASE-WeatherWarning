WeatherWarning - ARK Server API plugin

Weather event detection/suppression plugin.

CONFIG BEHAVIOUR
- Top-level Enabled: enables/disables the whole plugin.
- Per-event Enabled: true = allow the weather and show its warning.
- Per-event Enabled: false = suppress the detected weather start event.

Default config disables Fog and Clouds for testing.

IMPORTANT
Weather is implemented differently by maps/Blueprints. DebugMode logs weather-related ProcessEvent function names so rules can be tightened for each map. Clouds that are permanent parts of a map's sky material are not necessarily weather events and cannot be removed merely by suppressing a cloud weather event.

Build Release x64 against the matching ARK Server API/PDB.

HUD DISPLAY UPDATE
------------------
Weather warnings now use AShooterPlayerController::ClientServerNotificationSingle,
which feeds ARK's compact HUD notification queue used near the hotbar rather than
the large server-banner notification. MessageTypeID 9876 is used as a singleton
so repeated warnings replace the existing WeatherWarning entry.

HUD positioning test:
PrefixNewLines adds blank lines before the message.
PrefixSpaces adds leading spaces.
Change these in config.json without rebuilding.
Suggested start: PrefixNewLines=2, PrefixSpaces=4.
