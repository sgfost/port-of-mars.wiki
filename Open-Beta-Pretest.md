## Onboarding Flow

1. Go to https://staging.portofmars.asu.edu/ using Chrome or Firefox.

2. Click the `Sign In` button on the navigation bar or `Sign Up to Play` button on the landing page.

3. Met with a login page, choose `Sign In (Dev Mode)`. The other buttons are currently placeholders however the `Sign In With Google` button is partially implemented and you will be redirected to google but will not be signed in to Port of Mars upon returning.

![Screenshot from 2022-10-24 09-18-36](https://user-images.githubusercontent.com/46429375/197576109-1483ef7a-3489-489c-b1d7-25571df0d510.png)

4. After signing in as a test user, you will be redirected to the consent form, press `Grant Consent and Register` to agree.

5. You are now able to choose a username and confirm your email (the username field will be pre-filled with a randomly generated unique username, but can be changed to anything unique)

![Screenshot from 2022-10-24 09-26-27](https://user-images.githubusercontent.com/46429375/197577150-58fa7be3-60bf-405b-9297-0920b20b0ddb.png)

6. Press `Grant Consent to Participate` to continue. Currently in production, a user will be sent a verification email, however for testing this is disabled.

7. You should have been redirected to the player dashboard. To return here, press the link `Play` on the navigation bar at the top of the page.

![Screenshot from 2022-10-24 09-35-33](https://user-images.githubusercontent.com/46429375/197578680-ae836f99-71c5-4ca0-b45d-4cd7720938b9.png)

8. When the lobby is open, the button `Join Game Lobby` will be enabled, press it and you will be sent to the waiting lobby.

9. As before, as soon as 5 people are in the lobby, a game will begin. Otherwise, when the lobby closes (typically 5 minutes after the scheduled time), any players in the lobby will be sent into a game, filling the extra empty spaces with bots. This can also be forced in testing mode with the `Join Game` button.


## Scheduling a Game for Pretesting

`doc exec server yarn cli schedule create --date "2022-10-25T[TIME]-07:00" --before 60 --after 60`

Will schedule a game so that the lobby is open 1 hour before and after [TIME] Arizona time