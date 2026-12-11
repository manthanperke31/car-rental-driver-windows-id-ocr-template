# Windows .NET ID OCR project: Car Rental Driver Verification with the FaceOnLive SDK

> Confirm the driver's identity at handover against the booking.

**Engine:** Document service, port 8082  
**Deployment:** On-premise Windows  
**Language:** C#  
**SDK repo:** [ID-Card-Passport-Recognition-SDK-Windows](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows)

## Run it

1. Start the document service on port 8082 and activate it.
2. Run `dotnet run`.
3. Open the frontend page on the port shown in the console.

## Troubleshooting

- **`errorCode` not 0.** Check the status codes. `LICENSE_*` codes mean re-activate with a valid key.
- **Poor reads.** Use flat, evenly lit documents and test only with samples you have permission to use.

## How it works

```
Browser  ->  Backend (C#, :8000)  ->  FaceOnLive service (:8082)  ->  decision
```

The SDK does the biometric work on-premise. This project only moves data between the screen and the SDK and turns the result into a decision.

## Files

- `Program.cs`
- `DocumentClient.cs`
- `CarRentalDriver.csproj`

## Configuration

| Setting | Default | Purpose |
|---|---|---|
| `FACE_SDK_URL` | `http://127.0.0.1:8082` | Address of the on-premise service |
| `SdkService:BaseUrl` | `http://127.0.0.1:8082` | Service address in `appsettings.json` |

## About the use case

Handover desks need a short check that matches the driver to the licence and booking photo before keys are released.

Built to explore on-premise and on-device face checks. It is not hardened for production, so review the security notes before you ship.
