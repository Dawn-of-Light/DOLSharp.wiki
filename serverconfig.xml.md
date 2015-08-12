# Dawn of Light Server Configuration

The serverconfig.xml file is located in your DOL server "config" directory, this file is used for server startup.

## Server Basic Parameters

## Socket Listening Parameters

    <IP>0.0.0.0</IP>
    <Port>10300</Port>
    <UdpIP>0.0.0.0</UdpIP>
    <UdpPort>10400</UdpPort>
    // leave this untouched
    <RegionIP>127.0.0.1</RegionIP>
    <RegionPort>10400</RegionPort>
    <DetectRegionIP>True</DetectRegionIP>
    // this can be disabled most of the time
    <EnableUPnP>True</EnableUPnP>

The only parameters really needed here are "&lt;IP&gt;", "&lt;Port&gt;", "&lt;UdpIP&gt;", "&lt;UdpPort&gt;", these are meant to initialize socket listening for player packets, Set them accordingly to your Firewall Settings.

Other Parameters are meant for future use in case DOL Server implements multi-instances feature running a cluster farm of servers each one running a subset of Regions.

## Data Backend Parameters

## Dynamic Scripts / External Library References
