```
[
  {
    "lineMode": "connected",
    "target": [
      "alias(collectd.gcplot_com.disk-sda1.disk_ops.write,\"Write\")",
      "alias(collectd.gcplot_com.disk-sda1.disk_ops.read,\"Read\")"
    ],
    "title": "UI Disk",
    "height": "492",
    "width": "973",
    "_salt": "1482432582.667"
  },
  {
    "lineMode": "connected",
    "target": [
      "alias(collectd.graphite_gcplot_com.disk-sda.disk_ops.read,\"Read\")",
      "alias(collectd.graphite_gcplot_com.disk-sda.disk_ops.write,\"Write\")"
    ],
    "title": "Graphite Disk",
    "height": "492",
    "width": "973",
    "_salt": "1482432702.578"
  },
  {
    "lineMode": "connected",
    "target": [
      "alias(collectd.gs-eu-1_gcplot_com.disk-sda.disk_ops.read,\"Read 1\")",
      "alias(collectd.gs-eu-1_gcplot_com.disk-sda.disk_ops.write,\"Write 1\")",
      "alias(collectd.gs-eu-1_gcplot_com.disk-sdb.disk_ops.read,\"Read 2\")",
      "alias(collectd.gs-eu-1_gcplot_com.disk-sdb.disk_ops.write,\"Write 2\")"
    ],
    "title": "EU-1 Disk",
    "height": "492",
    "width": "973",
    "_salt": "1482432779.286"
  },
  {
    "lineMode": "connected",
    "target": [
      "alias(collectd.odb_gcplot_com.disk-sda.disk_ops.read,\"Read\")",
      "alias(collectd.odb_gcplot_com.disk-sda.disk_ops.write,\"Write\")"
    ],
    "title": "ODB/CSD Disk",
    "height": "492",
    "width": "973",
    "_salt": "1482432920.546"
  },
  {
    "lineMode": "connected",
    "target": [
      "alias(collectd.gcplot_com.load.load.shortterm,\"5m\")",
      "alias(collectd.gcplot_com.load.load.midterm,\"10m\")",
      "alias(collectd.gcplot_com.load.load.longterm,\"15m\")"
    ],
    "title": "UI Load",
    "height": "492",
    "width": "973",
    "_salt": "1482432995.605"
  },
  {
    "lineMode": "connected",
    "target": [
      "alias(collectd.graphite_gcplot_com.load.load.shortterm,\"5m\")",
      "alias(collectd.graphite_gcplot_com.load.load.midterm,\"10m\")",
      "alias(collectd.graphite_gcplot_com.load.load.longterm,\"15m\")"
    ],
    "title": "Graphite Load",
    "height": "492",
    "width": "973",
    "_salt": "1482432995.605"
  },
  {
    "lineMode": "connected",
    "target": [
      "alias(collectd.gs-eu-1_gcplot_com.load.load.shortterm,\"5m\")",
      "alias(collectd.gs-eu-1_gcplot_com.load.load.midterm,\"10m\")",
      "alias(collectd.gs-eu-1_gcplot_com.load.load.longterm,\"15m\")"
    ],
    "title": "EU-1 Load",
    "height": "492",
    "width": "973",
    "_salt": "1482432995.605"
  },
  {
    "lineMode": "connected",
    "target": [
      "alias(collectd.odb_gcplot_com.load.load.shortterm,\"5m\")",
      "alias(collectd.odb_gcplot_com.load.load.midterm,\"10m\")",
      "alias(collectd.odb_gcplot_com.load.load.longterm,\"15m\")"
    ],
    "title": "ODB/CSD Load",
    "height": "492",
    "width": "973",
    "_salt": "1482432995.605"
  },
  {
    "lineMode": "connected",
    "target": [
      "alias(collectd.gcplot_com.interface-eth0.if_packets.rx,\"Receive\")",
      "alias(collectd.gcplot_com.interface-eth0.if_packets.tx,\"Transmit\")"
    ],
    "title": "UI eth0",
    "height": "492",
    "width": "973",
    "_salt": "1482433197.475"
  },
  {
    "lineMode": "connected",
    "target": [
      "alias(collectd.graphite_gcplot_com.interface-eth0.if_packets.rx,\"Receive\")",
      "alias(collectd.graphite_gcplot_com.interface-eth0.if_packets.tx,\"Transmit\")"
    ],
    "title": "Graphite eth0",
    "height": "492",
    "width": "973",
    "_salt": "1482433197.475"
  },
  {
    "lineMode": "connected",
    "target": [
      "alias(collectd.gs-eu-1_gcplot_com.interface-eth0.if_packets.rx,\"Receive\")",
      "alias(collectd.gs-eu-1_gcplot_com.interface-eth0.if_packets.tx,\"Transmit\")"
    ],
    "title": "EU-1 eth0",
    "height": "492",
    "width": "973",
    "_salt": "1482433197.475"
  },
  {
    "lineMode": "connected",
    "target": [
      "alias(collectd.odb_gcplot_com.interface-eth0.if_packets.rx,\"Receive\")",
      "alias(collectd.odb_gcplot_com.interface-eth0.if_packets.tx,\"Transmit\")"
    ],
    "title": "ODB/CSD eth0",
    "height": "492",
    "width": "973",
    "_salt": "1482433197.475"
  },
  {
    "width": "586",
    "height": "308",
    "target": [
      "alias(gs-eu-1.gcplot.com.requests._user_confirm.count,\"Confirmed\")",
      "alias(gs-eu-1.gcplot.com.mail.sent.count,\"Count\")"
    ],
    "_salt": "1485890116.983",
    "title": "Sent Mail"
  },
  {
    "width": "586",
    "height": "308",
    "target": [
      "alias(gs-eu-1.gcplot.com.requests._gc_jvm_log_process.count,\"Count\")"
    ],
    "_salt": "1485890203.415",
    "title": "Log Files Processed"
  },
  {
    "width": "586",
    "height": "308",
    "target": [
      "alias(gs-eu-1.gcplot.com.requests._gc_jvm_log_process.errors.count,\"Count\")"
    ],
    "_salt": "1485890242.965",
    "title": "Log File Process - Errors"
  },
  {
    "width": "586",
    "height": "308",
    "target": [
      "alias(gs-eu-1.gcplot.com.requests._gc_jvm_events_full_sample_stream.count,\"Success\")",
      "alias(gs-eu-1.gcplot.com.requests._gc_jvm_events_full_sample_stream.errors.count,\"Errors\")"
    ],
    "_salt": "1487318671.275",
    "title": "View Analyse"
  },
  {
    "width": "586",
    "height": "308",
    "target": [
      "alias(gs-eu-1.gcplot.com.requests._user_login.count,\"Count\")"
    ],
    "_salt": "1487318939.611",
    "title": "Log In"
  }
]
```