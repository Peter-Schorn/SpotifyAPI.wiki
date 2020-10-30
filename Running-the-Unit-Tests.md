# Running the Unit Tests

In order to run the unit tests, you must first retrieve a client id and client secret by going to the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard/login) and creating an app. You must add the following redirect URI:

```
http://localhost
```

Next create a JSON file with your client id and client secret in the following format:

```
{
    "client_id": "abcabcabcabcabcabcabcabcabcabcabcabc",
    "client_secret": "abcabcabcabcabcabcabcabcabcabcabca"
}
```

Then, open the test plan at `SpotifyAPI/Tests/SpotifyWebAPIMainTestPlan.xctestplan`, select the configurations tab, and set the path to the above file for the environment variable `spotify_credentials_path`. You are also strongly encouraged to assign a folder path to the environment variable `data_dump_folder`. If JSON data from the Spotify web API cannot be decoded into the expected response type, it will be saved to this folder. Don't forget to check the check boxes.

<a href="https://ibb.co/L9J1By2"><img src="https://i.ibb.co/F80zc1j/Screen-Shot-2020-10-30-at-6-25-28-AM.png" alt="Screen-Shot-2020-10-30-at-6-25-28-AM" border="0"></a>

**In order for the tests to pass, you must have at least one active Spotify device and at least two available devices**. You can ensure that a device is active by playing content on it.

Select the `SpotifyAPI-Package` scheme and choose Product > Test from the menu bar in order to run the tests. Dozens of times, a URL will be opened in your browser and you will be asked to login with your Spotify account. After you log in and are redirected, paste the URL you were redirected to into the console.