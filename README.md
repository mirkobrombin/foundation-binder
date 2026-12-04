# binder

Android's binder IPC for Foundation programs: open `/dev/binder`, register a service with
`servicemanager`, call other services and answer the calls that arrive. No libbinder, no C.

| Area | API |
| --- | --- |
| Process | `OpenProcess`, `Process.Call`, `Process.Send`, `Process.Done`, `Process.Serve`, `Process.ServeFor`, `Process.Keep`, `Process.Forget` |
| Serving | `Service` (contract with `Transact`), `Incoming`, `Reply` |
| Parcels | `NewParcel`; `Parcel.Word32`, `Int32`, `Word64`, `Bool`, `String16`, `NullString16`, `InterfaceToken`, `BeginStructure`, `EndStructure`, `Local`, `Remote`, `NullBinder`, `FileDescriptor`, `ParcelFileDescriptor`, `Parcelable`, `Append`, `Success`, `ServiceError` |
| Reading | `Reader.Word32`, `Int32`, `Word64`, `Float`, `Bool`, `String16`, `InterfaceToken`, `Structure`, `Present`, `Parcelable`, `SkipParcelable`, `SkipParcelables`, `SkipWords`, `ParcelFileDescriptor`, `Object`, `Skip`, `Seek`, `Failed` |
| Java bundles | `Parcel.BeginBundle`, `EndBundle`, `NullBundle`, `BeginParcelableValue`, `EndValue` |
| Shell commands | `ShellCommandParcel`, `ShellCommandCall` |
| Codes | `FirstCall`, `PingCall`, `InterfaceCall`, `VersionCall`, `HashCall`, `UnknownTransaction` |

Parcels follow the kernel binder layout of Android 16 and later: the `SYST` header, UTF-16
strings and binder objects marked with VINTF stability. Ping calls are answered by the package.
`Serve` runs on one thread. `Transact` receives the process, so a service can call other binders before it replies, as some HALs must. `ServeFor` serves until a deadline, so a single thread can also send calls of its own between transactions. Descriptors a transaction brings are closed once it has been served; `Reader.ParcelFileDescriptor` returns a duplicate the caller owns.

## Use

```
dependency binder ^0.1.2 registry foundation
```

```foundation
import binder

struct Hello implements binder.Service {
    fn Transact(
        &self,
        call binder.Incoming,
        &data binder.Reader,
        &reply binder.Parcel,
        &process binder.Process
    ) bool {
        if call.Code == binder.InterfaceCall() {
            reply.String16("example.IHello")
            return true
        }
        false
    }
}

fn register() i32 {
    const opened = binder.OpenProcess(0) else error {
        return 1
    }
    var process = opened
    var hello = Hello {}
    var parcel = binder.NewParcel()
    parcel.InterfaceToken("android.os.IServiceManager")
    parcel.String16("example.IHello/default")
    parcel.Local(1)
    parcel.Bool(false)
    parcel.Int32(8)
    const reply = process.Call(0, 5, parcel, &hello) else error {
        return 2
    }
    process.Done(reply)
    process.Serve(&hello)
}
```

Code 5 is `addService` in the `IServiceManager` of Android 16 and 17. Build the program with
`--static` to run it from an Android init script. `OpenProcess` makes the process ignore signal
35, which debuggerd sends to collect stacks: a static program has no bionic handler for it and
would otherwise end.

## License

MIT or Apache 2.0, at your option.
