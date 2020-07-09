# Console Output Analysis 

This page will document some of the standard output to the console providing some explanation of the abbreviations and format.

## General Events
### Adding Recording
`/video/peck_west: added 120M 798B in 2 recordings (4/38675, 4/38676), deleted 0B in 0 (), GCed 0 recordings ().`

"GCed" = garbage collected, or disposed of [db.rs 1032](https://github.com/jlpoolen/moonfire-nvr/blob/master/db/db.rs#L1032)  For breakout of the various numbers, see:

    jlpoole@ares /usr/local/src/moonfire/moonfire-nvr $ find . -type f -name "*.rs" |xargs grep --context=5 GCed
    ./db/db.rs-        let mut log_msg = String::with_capacity(256);
    ./db/db.rs-        for (&dir_id, log) in &dir_logs {
    ./db/db.rs-            let dir = self.sample_file_dirs_by_id.get(&dir_id).unwrap();
    ./db/db.rs-            write!(&mut log_msg,
    ./db/db.rs-                   "\n{}: added {}B in {} recordings ({}), deleted {}B in {} ({}), \
    ./db/db.rs:                   GCed {} recordings ({}).",
    ./db/db.rs-                   &dir.path, &encode_size(log.added_bytes), log.added.len(),
    ./db/db.rs-                   log.added.iter().join(", "), &encode_size(log.deleted_bytes), log.deleted.len(),
    ./db/db.rs-                   log.deleted.iter().join(", "), log.gced.len(),
    ./db/db.rs-                   log.gced.iter().join(", ")).unwrap();
    ./db/db.rs-        }
    jlpoole@ares /usr/local/src/moonfire/moonfire-nvr $

## Garbage Collecting

## Out-of-disk-space

`
W0709 082232.593 s-garage_west-main moonfire_base::clock] sleeping for Duration { secs: 1, nanos: 0 } after error: Os { code: 28, kind: Other, message: "No space left on device" }
`
where
     s-peck_east-main = name of disk space area
