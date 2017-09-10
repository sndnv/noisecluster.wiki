## Wireless cluster with four nodes (1 source + 3 targets)

* 1 node running ```vili``` on Windows
* 3 nodes running ```ve``` on Raspbian
* Using ```unicast UDP``` for transport

> The configuration for all target nodes is identical except for the following options that need to be unique:
* ```noisecluster.ve.control.messengerName```
* ```noisecluster.ve.control.local.host```

### ```vili``` ```application.conf```
```javascript
play.http.secret.key = "changeme"

play.i18n {
  langs = ["en"]
}

play.filters {
  csrf {
    bypassCorsTrustedOrigins = false
    token.sign = true
  }

  headers {
    frameOptions = "DENY"
    xssProtection = "1; mode=block"
    contentTypeOptions = "nosniff"
    permittedCrossDomainPolicies = "master-only"
    contentSecurityPolicy = null
  }

  hosts {
    # Allow requests to example.com, its subdomains, and localhost:9000.
    allowed = [".", "localhost:9000"]
  }
}

play.ws.ssl.loose.acceptAnyCertificate = true

akka.extensions = ["akka.cluster.pubsub.DistributedPubSub"]
akka.actor.provider = "akka.cluster.ClusterActorRefProvider"
akka.remote.netty.tcp.port = 0
akka.remote.netty.tcp.hostname = "localhost"
akka.actor.serializers.java = "akka.serialization.JavaSerializer"
akka.actor.serialization-bindings {
  "noisecluster.jvm.control.cluster.Messages$StartAudio" = java
  "noisecluster.jvm.control.cluster.Messages$StopAudio" = java
  "noisecluster.jvm.control.cluster.Messages$StartTransport" = java
  "noisecluster.jvm.control.cluster.Messages$StopTransport" = java
  "noisecluster.jvm.control.cluster.Messages$StopApplication" = java
  "noisecluster.jvm.control.cluster.Messages$StopHost" = java
  "noisecluster.jvm.control.cluster.Messages$SetHostVolume" = java
  "noisecluster.jvm.control.cluster.Messages$MuteHost" = java
  "noisecluster.jvm.control.cluster.Messages$UnmuteHost" = java
  "noisecluster.jvm.control.cluster.Messages$RegisterSource" = java
  "noisecluster.jvm.control.cluster.Messages$RegisterTarget" = java
  "noisecluster.jvm.control.cluster.Messages$Ping" = java
  "noisecluster.jvm.control.cluster.Messages$Pong" = java
}
akka.loggers = ["akka.event.slf4j.Slf4jLogger"]

noisecluster.vili {
  actionTimeout = 3 //timeout (in seconds) for various system actions
  interopDllPath = "lib/noisecluster.j4n.dll"

  audio {
    format {
      sampleRate = 48000
      sampleSizeInBits = 16
    }
  }

  control {
    systemName = "noisecluster" //needs to be the same on all nodes
    messengerName = "testSource0" //needs to be unique
    pingInterval = 5 //number of seconds between node status updates
    cluster {
      host = "192.168.0.50"
      port = 50040
    }
    local {
      host = "192.168.0.50"
      port = 50040
    }
  }

  transport {
    provider = "unicast-udp" //'multicast-udp', 'unicast-udp' or 'aeron'
    debuggingEnabled = false
    udp {
      unicast-targets {
        rpi0 {
          address = "192.168.0.210"
          port = 50042
        }
        rpi1 {
          address = "192.168.0.211"
          port = 50042
        }
        rpi2 {
          address = "192.168.0.212"
          port = 50042
        }
      }
      localPort = 50042
    }
  }

  app {
    stopTimeout = 0
  }
}
```

### ```vili``` ```logback.xml```
```xml
<!-- https://www.playframework.com/documentation/latest/SettingsLogger -->
<configuration>
    <conversionRule conversionWord="coloredLevel" converterClass="play.api.libs.logback.ColoredLevel"/>

    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%coloredLevel %logger{15} - %message%n%xException{10}</pattern>
        </encoder>
    </appender>

    <logger name="play" level="INFO"/>
    <logger name="application" level="DEBUG"/>
    <logger name="audit" level="TRACE"/>
    <logger name="core3" level="TRACE"/>
    <logger name="vili" level="TRACE"/>
    <logger name="metrics" level="TRACE"/>
    <logger name="trace" level="TRACE"/>
    <logger name="ui" level="TRACE"/>

    <logger name="com.gargoylesoftware.htmlunit.javascript" level="OFF"/>

    <root level="DEBUG">
        <appender-ref ref="STDOUT"/>
    </root>

</configuration>
```

### ```ve``` ```application.conf``` on ```rpi0```
```javascript
akka.extensions = ["akka.cluster.pubsub.DistributedPubSub"]
akka.actor.provider = "akka.cluster.ClusterActorRefProvider"
akka.remote.netty.tcp.port = 0
akka.remote.netty.tcp.hostname = "localhost"
akka.actor.serializers.java = "akka.serialization.JavaSerializer"
akka.actor.serialization-bindings {
  "noisecluster.jvm.control.cluster.Messages$StartAudio" = java
  "noisecluster.jvm.control.cluster.Messages$StopAudio" = java
  "noisecluster.jvm.control.cluster.Messages$StartTransport" = java
  "noisecluster.jvm.control.cluster.Messages$StopTransport" = java
  "noisecluster.jvm.control.cluster.Messages$StopApplication" = java
  "noisecluster.jvm.control.cluster.Messages$StopHost" = java
  "noisecluster.jvm.control.cluster.Messages$RegisterSource" = java
  "noisecluster.jvm.control.cluster.Messages$RegisterTarget" = java
  "noisecluster.jvm.control.cluster.Messages$Ping" = java
  "noisecluster.jvm.control.cluster.Messages$Pong" = java
}
akka.loggers = ["akka.event.slf4j.Slf4jLogger"]

noisecluster.ve {
  audio {
    format {
      sampleRate = 48000
      sampleSizeInBits = 16
      channels = 2
      signed = true
      bigEndian = false
    }
    start {
      volume = 75
      muted = false
    }
  }

  control {
    systemName = "noisecluster" //needs to be the same on all nodes
    messengerName = "testTarget0" //needs to be unique
    cluster {
      host = "192.168.0.50"
      port = 50040
    }
    local {
      host = "192.168.0.210"
      port = 50041
      actions {
        lastSourceDown {
          service = "application"
          action = "stop"
          delay = 15 //in seconds
        }
      }
    }
  }

  transport {
    provider = "udp" //'udp' or 'aeron'
    debuggingEnabled = false
    udp {
      port = 50042
    }
  }

  host {
    stopTimeout = 10
  }

  app {
    serviceName = "ve"
    stopTimeout = 5
  }
}
```

### ```ve``` ```application.conf``` on ```rpi1```
```javascript
akka.extensions = ["akka.cluster.pubsub.DistributedPubSub"]
akka.actor.provider = "akka.cluster.ClusterActorRefProvider"
akka.remote.netty.tcp.port = 0
akka.remote.netty.tcp.hostname = "localhost"
akka.actor.serializers.java = "akka.serialization.JavaSerializer"
akka.actor.serialization-bindings {
  "noisecluster.jvm.control.cluster.Messages$StartAudio" = java
  "noisecluster.jvm.control.cluster.Messages$StopAudio" = java
  "noisecluster.jvm.control.cluster.Messages$StartTransport" = java
  "noisecluster.jvm.control.cluster.Messages$StopTransport" = java
  "noisecluster.jvm.control.cluster.Messages$StopApplication" = java
  "noisecluster.jvm.control.cluster.Messages$StopHost" = java
  "noisecluster.jvm.control.cluster.Messages$RegisterSource" = java
  "noisecluster.jvm.control.cluster.Messages$RegisterTarget" = java
  "noisecluster.jvm.control.cluster.Messages$Ping" = java
  "noisecluster.jvm.control.cluster.Messages$Pong" = java
}
akka.loggers = ["akka.event.slf4j.Slf4jLogger"]

noisecluster.ve {
  audio {
    format {
      sampleRate = 48000
      sampleSizeInBits = 16
      channels = 2
      signed = true
      bigEndian = false
    }
    start {
      volume = 75
      muted = false
    }
  }

  control {
    systemName = "noisecluster" //needs to be the same on all nodes
    messengerName = "testTarget1" //needs to be unique
    cluster {
      host = "192.168.0.50"
      port = 50040
    }
    local {
      host = "192.168.0.211"
      port = 50041
      actions {
        lastSourceDown {
          service = "application"
          action = "stop"
          delay = 15 //in seconds
        }
      }
    }
  }

  transport {
    provider = "udp" //'udp' or 'aeron'
    debuggingEnabled = false
    udp {
      port = 50042
    }
  }

  host {
    stopTimeout = 10
  }

  app {
    serviceName = "ve"
    stopTimeout = 5
  }
}
```

### ```ve``` ```application.conf``` on ```rpi2```
```javascript
akka.extensions = ["akka.cluster.pubsub.DistributedPubSub"]
akka.actor.provider = "akka.cluster.ClusterActorRefProvider"
akka.remote.netty.tcp.port = 0
akka.remote.netty.tcp.hostname = "localhost"
akka.actor.serializers.java = "akka.serialization.JavaSerializer"
akka.actor.serialization-bindings {
  "noisecluster.jvm.control.cluster.Messages$StartAudio" = java
  "noisecluster.jvm.control.cluster.Messages$StopAudio" = java
  "noisecluster.jvm.control.cluster.Messages$StartTransport" = java
  "noisecluster.jvm.control.cluster.Messages$StopTransport" = java
  "noisecluster.jvm.control.cluster.Messages$StopApplication" = java
  "noisecluster.jvm.control.cluster.Messages$StopHost" = java
  "noisecluster.jvm.control.cluster.Messages$RegisterSource" = java
  "noisecluster.jvm.control.cluster.Messages$RegisterTarget" = java
  "noisecluster.jvm.control.cluster.Messages$Ping" = java
  "noisecluster.jvm.control.cluster.Messages$Pong" = java
}
akka.loggers = ["akka.event.slf4j.Slf4jLogger"]

noisecluster.ve {
  audio {
    format {
      sampleRate = 48000
      sampleSizeInBits = 16
      channels = 2
      signed = true
      bigEndian = false
    }
    start {
      volume = 75
      muted = false
    }
  }

  control {
    systemName = "noisecluster" //needs to be the same on all nodes
    messengerName = "testTarget2" //needs to be unique
    cluster {
      host = "192.168.0.50"
      port = 50040
    }
    local {
      host = "192.168.0.212"
      port = 50041
      actions {
        lastSourceDown {
          service = "application"
          action = "stop"
          delay = 15 //in seconds
        }
      }
    }
  }

  transport {
    provider = "udp" //'udp' or 'aeron'
    debuggingEnabled = false
    udp {
      port = 50042
    }
  }

  host {
    stopTimeout = 10
  }

  app {
    serviceName = "ve"
    stopTimeout = 5
  }
}
```

### ```ve``` ```logback.xml``` on ```all nodes```
```xml
<configuration>
    <appender name="FILE" class="ch.qos.logback.core.FileAppender">
        <file>logs/ve.log</file>
        <append>true</append>
        <encoder>
            <pattern>%date{yyyy-MM-dd} %X{akkaTimestamp} %-5level[%thread] %logger{1} - %msg%n</pattern>
        </encoder>
    </appender>

    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%logger{15} - %message%n%xException{10}</pattern>
        </encoder>
    </appender>

    <root level="DEBUG">
        <appender-ref ref="STDOUT"/>
    </root>
</configuration>
```