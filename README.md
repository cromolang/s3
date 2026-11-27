# S3 for Cromo

A client of S3 for a [Cromo](https://cromolang.org) program: buckets, objects, files larger than the memory sent and taken in parts, and addresses that let someone read or write one object for a while. For AWS and for the stores that speak the same protocol: MinIO, Cloudflare R2, Backblaze B2, Ceph, Garage, SeaweedFS. Written in Cromo, on `std.http`, `std.crypto` and `std.xml`: it brings no library with it.

```sh
cromo get github.com/cromolang/s3
```

```cromo
import s3

i32 main() {
    s3.Client store = s3.connect("https://s3.example.com", "us-east-1", "the access key", "the secret key")

    store.putText("photos", "notes/today.txt", "hello")
    println("{}", store.getText("photos", "notes/today.txt"))

    store.upload("photos", "2026/trip.zip", "C:/data/trip.zip")
    for (s3.Object each in store.list("photos", "2026/")) {
        println("{:>12} {}", each.size, each.key)
    }
    println("{}", store.presignGet("photos", "2026/trip.zip", 3600))   // a link good for an hour
    ret 0
}
```

## Connecting

- `s3.connect(endpoint, region, accessKey, secretKey)` gives a `Client` of a store at an address, as `"https://s3.example.com"` or `"http://localhost:9000"`, with the bucket in the path of the URLs: the way of the stores that people run themselves. The region is the one the store is set with: `"us-east-1"` when it says nothing, `"auto"` for Cloudflare R2, `"garage"` for a Garage.
- `s3.aws(region, accessKey, secretKey)` gives a client of S3 of AWS in a region, as `"eu-central-1"`, with the bucket in the name of the host, as AWS wants.
- The fields of a client can be set after: `virtualHost`, true for the bucket in the name of the host; `sessionToken`, for the temporary keys of STS; `partSize`, the size of the parts of the large files, 16 MiB at the start.

Nothing is asked to the store when the client is made. The methods are `const`: the tasks of a server use the same client at once, and it keeps its connections open for the next requests.

## Buckets

- `buckets()` gives the `s3.Bucket` of the account, each with its `name` and when it was `created`.
- `createBucket(name)`, `removeBucket(name)`, which wants it empty, and `bucketExists(name)`. A bucket that is there already is a `Failure` for most stores; some take the request again.

## Objects

- `put(bucket, key, bytes)` and `putText(bucket, key, text)` write an object, in place of the one with that key. `putWith(bucket, key, bytes, options)` takes an `s3.Options`: `contentType`, `cacheControl` and `metadata`, a map of names and values of the program.
- `get(bucket, key)` gives its bytes and `getText(bucket, key)` its text; `getRange(bucket, key, from, count)` a piece of it.
- `info(bucket, key)` gives an `s3.Object` without the bytes: `key`, `size`, `etag`, `modified`, `contentType` and `metadata`. `exists(bucket, key)` says whether it is there.
- `remove(bucket, key)` removes it; one that is not there is not an error, as for S3.
- `copyObject(fromBucket, fromKey, toBucket, toKey)` copies it inside the store, up to 5 GB.

## Listing

- `list(bucket, prefix)` gives all the objects whose key starts with the prefix, `""` for all of them, in the order of their keys. The store gives a thousand at a time: the client asks as many times as it takes.
- `listFolder(bucket, prefix)` gives what is right under a prefix, as the content of a folder: an `s3.Listing` with `objects`, those without a `/` after the prefix, and `folders`, the prefixes of the others, as `"2026/photos/"`.

## Files

- `upload(bucket, key, path)` sends a file. One larger than `partSize` goes in parts, read from the file one at a time: a file larger than the memory is fine, up to 10000 parts. If a part fails, what was sent is taken away from the store. `uploadWith` takes the `s3.Options`.
- `download(bucket, key, path)` takes an object into a file, `partSize` bytes at a time.

## Addresses for who has no keys

- `presignGet(bucket, key, seconds)` gives an address that lets who has it read the object with a GET for that many seconds, up to 7 days: a link for a browser.
- `presignPut(bucket, key, seconds)` gives one that lets who has it write the object with a PUT: a page sends a file straight to the store, without passing through the server.

Nothing is asked to the store to make them.

## Errors

An answer of the store that says no is an `s3.Failure`, an exception with `status`, the status of HTTP, and `code`, the code of S3: `"NoSuchKey"`, `"NoSuchBucket"`, `"AccessDenied"`, `"SignatureDoesNotMatch"`, `"BucketAlreadyOwnedByYou"`, `"BucketNotEmpty"`. Its `message()` says what was being done and what the store answered. A failure of the network is an `Error` of `std.http`.

```cromo
try {
    list<u8> data = store.get("photos", "missing.jpg")
} catch (s3.Failure e) {
    if (e.code == "NoSuchKey") {
        println("it is not there")
    }
}
```

## Limits of this version

- No versions of the objects, no ACL, no policies, no rules of lifecycle, no tags, no encryption with keys of the client, and no removal of many objects in one request.
- An object read with `get` is whole in memory, as one written with `put`: `download`, `upload` and `getRange` are for the large ones.
- The parts of a large file go one after the other, not several at once.
- The requests have the timeouts of `std.http`: 30 seconds for each read and write, none for connecting.
- The package signs with Signature Version 4, and its signatures are checked against the examples that AWS publishes. The whole client was tried against Garage 1.0.1, and against a store written for its tests, which checks every signature by itself, on Windows and on Linux. It was not tried against AWS itself yet, and it was not reviewed by others.

## The versions

| This package | Cromo |
|---|---|
| v0.1.0 | 0.99.0 or later |

## Developing it

```sh
cromo test s3.cro                # the signatures and the addresses, without a store
cromo run testdata/check.cro     # the whole client, against a store in memory
```

`testdata/check.cro` tries every method of the client. Without the variable `CROMO_TEST_S3` it starts a small store of its own, in memory. With it, the store is a real one:

```sh
CROMO_TEST_S3="http://localhost:9000|us-east-1|accessKey|secretKey" cromo run testdata/check.cro
```

It makes a bucket with a random name there, and removes it at the end. The stores do not answer all the same: Garage takes a bucket made twice, and says `AccessDenied` where others say `SignatureDoesNotMatch`; the check takes both.

## License

MIT: see `LICENSE`.
