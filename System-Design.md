A ``noisecluster`` system consists of at least one source and one or more targets that form an [Akka cluster](http://doc.akka.io/docs/akka/current/scala/common/cluster.html). A source would normally act as the system's control node, providing a user interface for managing all connected nodes and a target would normally only accept audio data and render it. The clustering is only used for managing nodes (starting/stopping audio, changing volume, etc); the actual audio data transfer is done via dedicated transport channels.

> Currently, the only available applications are ``vili`` (running on Windows as a source) and ``ve`` (running on Linux as a target).

## System Components

### Source
A source is responsible for the audio capture and, currently, for providing a management interface for the entire system.

### Target
A target is responsible for rendering incoming audio data and acting on management requests.

> A target can accept data and management requests from multiple sources and multiple sources can coexist in the same cluster, however, ``vili`` (being the only available source) is not capable of cooperating with other sources or multiple instances of itself. It has not been tested whether that affects the end user experience.

## Applications

### vili
``vili`` is a Windows-only application that acts as a ``noisecluster`` source. It uses [Play](https://www.playframework.com/) for creating the management UI, the [C# ``noisecluster`` library](https://github.com/sndnv/noisecluster/tree/master/noisecluster-win) to do audio capture and transport and the [Scala ``noisecluster`` library](https://github.com/sndnv/noisecluster/tree/master/noisecluster-jvm) for cluster management.

### ve
``ve`` is a Linux-only application that performs the duties of a ``noisecluster`` target. It is based entirely on the [Scala ``noisecluster`` library](https://github.com/sndnv/noisecluster/tree/master/noisecluster-jvm).

### Application Components

#### Audio
The audio component performs audio capture on rendering on the host system. A source will normally only capture audio data and a target will only render audio data sent to it. Additional functionality (such as controlling the volume) may also be available, based on the capabilities of the host system and the ``noisecluster`` application running on it.

#### Control
The control component handles cluster management and is responsible for passing management requests created by the user, such as starting/stopping the audio/transport, changing the host volume, stopping the application, etc.

#### Transport
The transport component is responsible for transferring audio data from a source to all targets. Currently, only [Aeron](https://github.com/real-logic/aeron) and basic UDP transport providers are supported.