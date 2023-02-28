Currently following probes don't fully support additional labels:

__EXTERNAL, UDP, UDPLISTENER__
   * We currently key off of only target name, so if you've multiple targets with same name but different labels and ports, their additional labels will be mixed up.

__GRPC__
   * It's not implemented at all yet.