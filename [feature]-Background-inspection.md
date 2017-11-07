##### Table of Contents
* [Description](https://github.com/interiorem/elliptics/wiki/%5Bfeature%5D-Background-inspection/_edit#description)
* [Statistics](https://github.com/interiorem/elliptics/wiki/%5Bfeature%5D-Background-inspection/_edit#statistics)
* [C++ API](https://github.com/interiorem/elliptics/wiki/%5Bfeature%5D-Background-inspection/_edit#c-api)
* [Python API](https://github.com/interiorem/elliptics/wiki/%5Bfeature%5D-Background-inspection/_edit#python-api)
* [dnet_client API](https://github.com/interiorem/elliptics/wiki/%5Bfeature%5D-Background-inspection/_edit#dnet_client-api)

## Description
Starting from [Elliptics v2.27.4.1](https://github.com/interiorem/elliptics/commit/75120919d5f57b1d00fe113a975b1258b14c30ef) and [Eblob v0.24.0](https://github.com/interiorem/eblob/commit/3fde089dbd2eba8f18de031df8d4f05bd3493b4a) backend supports background inspection which verifies all stored records' checksums. Records with failed verification are marked by flag `BLOB_DISK_CTL_CORRUPTED` in addition to current flags. In the same way every record with failed verification found while reading will be marked by `BLOB_DISK_CTL_CORRUPTED`.

Currently `BLOB_DISK_CTL_CORRUPTED` flag is used for statistical purposes only.

## Statistics
Statistics of found corrupted records are available via `backend` monitor category and `data.stat` file.

### Monitor
`summary_stats` and statistics for each blob in `base_stats` were supplemented by `records_corrupted` and `records_corrupted_size`.

**NB! Old `records_corrupted` was renamed to `indexes_corrupted`**.

### `data.stat` file
`SUMMARY` and each `BASE: *` were supplemented by `records_corrupted` and `records_corrupted_size`.

**NB! Old `records_corrupted` was renamed to `indexes_corrupted`**.

## Client API
Client API allows follow:
* request start background inspection
* request stop background inspection
* request backend's status which includes background inspection status

### C++ API
* request start background inspection:
```C++
async_backend_control_result
ioremap::elliptics::session::start_inspect(const address &addr, uint32_t backend_id);
```
* request stop background inspection:
```C++
async_backend_control_result
ioremap::elliptics::session::stop_inspect(const address &addr, uint32_t backend_id);
```
* request backend's status which includes background inspection status:
```C++
async_backend_status_result
ioremap::elliptics::session::request_backends_status(const address &addr);
```

### Python API
* request start background inspection:
```Python
elliptics.Session.start_inspect(self, address, backend_id)
```
* request stop background inspection:
```Python
elliptics.Session.stop_inspect(self, address, backend_id)
```
* request backend's status which includes background inspection status:
```Python
elliptics.Session.request_backends_status(self, address)
```

### dnet_client API
* request start background inspection:
```bash
dnet_client backend --backend=BACKEND_ID inspect
```
* request stop background inspection:
```bash
dnet_client backend --backend=BACKEND_ID stop_inspect
```
* request backend's status which includes background inspection status:
```
dnet_client backend --backend=BACKEND_ID status
```