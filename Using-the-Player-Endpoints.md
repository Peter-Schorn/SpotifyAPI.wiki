When performing a player command that is restricted, [`SpotifyPlayerError`](https://peter-schorn.github.io/SpotifyAPI/Structs/SpotifyPlayerError.html) will be returned.  It contains the following properties:

* `message`: A short description of the cause of the error.
* `reason`: A [player error reason](https://developer.spotify.com/documentation/web-api/reference/object-model/#player-error-reasons), modeled by [`SpotifyPlayerError.ErrorReason`](https://peter-schorn.github.io/SpotifyAPI/Structs/SpotifyPlayerError/ErrorReason.html).
* `statusCode`: The HTTP status code that is also returned in the response header.

Unfortunately, there is a bug at the moment with the Spotify web API in which  `ErrorReason.unkown` is return in cases where a more specific error would be expected. For example, trying to skip to the previous track when there is no previous track in the context returns this error instead of `ErrorReason.noPreviousTrack`.

## "Player command failed: No active device found"

 Just because you have a Spotify client (e.g., the mobile app, the desktop application, or the web player) open does not necessarily mean it is considered an *active* device, it just means that device is *available*. When content is playing on a device, it is considered active. When playback ceases on a device, it typically becomes inactive only a few minutes later. 

While your program is running, you can use the [available devices endpoint](https://developer.spotify.com/console/get-users-available-devices/) on the Spotify web API console to check which devices are active and/or available.

If you use [`SpotifyAPI.play(_:deviceId:)`](https://peter-schorn.github.io/SpotifyAPI/Classes/SpotifyAPI.html#/s:13SpotifyWebAPI0aC0CA2A0A25ScopeAuthorizationManagerRzrlE4play_8deviceId7Combine12AnyPublisherVyyts5Error_pGAA15PlaybackRequestV_SSSgtF) and leave `deviceId` as `nil`, you will get a "Player command failed: No active device found" error if there is no currently active device.  To solve this problem, you should first make a call to [`SpotifyAPI.availableDevices()`](https://peter-schorn.github.io/SpotifyAPI/Classes/SpotifyAPI.html#/s:13SpotifyWebAPI0aC0CA2A0A25ScopeAuthorizationManagerRzrlE16availableDevices7Combine12AnyPublisherVySayAA6DeviceVGs5Error_pGyF) to check if the user has any active devices (each [`Device`](https://peter-schorn.github.io/SpotifyAPI/Structs/Device.html#/s:13SpotifyWebAPI6DeviceV8isActiveSbvp) has an `isActive` boolean property). If the user does have an active device, then target that one for playback commands. If there is no active device, then just use the first device with a non-`nil` `id` and that is not restricted. A restricted device will not accept any web API commands. For example:

```swift
var cancellables: Set<AnyCancellable> = []

let track = "spotify:track:6FBPOJLxUZEair6x4kLDhf"
let playbackRequest = PlaybackRequest(track)

spotifyAPI.availableDevices()
    .flatMap { devices -> AnyPublisher<Void, Error> in

        let deviceId: String

        // If there is an actice device, then it's usually a good idea
        // to use that one.
        if let activeDeviceId = devices.first(where: { device in
            device.isActive && !device.isRestricted && device.id != nil
        })?.id {
            deviceId = activeDeviceId
        }
        // Else, just use the first device with a non-`nil` `id` and that
        // is not restricted. A restricted device will not accept any web
        // API commands.
        else if let nonActiveDeviceId = devices.first(where: { device in
            device.id != nil && !device.isRestricted
        })?.id {
            deviceId = nonActiveDeviceId
        }
        else {
            return SpotifyLocalError.other("no devices available")
                .anyFailingPublisher()
        }

        return spotifyAPI.play(playbackRequest, deviceId: deviceId)

    }
    .sink(receiveCompletion: { completion in
        print("completion:", completion)
    })
    .store(in: &cancellables)
```