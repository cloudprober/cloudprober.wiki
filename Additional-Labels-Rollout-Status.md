See https://cloudprober.org/how-to/additional-labels/ for reference.

Currently following probes don't fully support additional labels:

__GRPC, EXTERNAL, UDP, UDPLISTENER__
   * These probes currently use only target names in additional label computation, so you cannot use target labels and port to in additional labels.
