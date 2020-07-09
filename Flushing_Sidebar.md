Learn more about "Flush" events:

        jlpoole@ares /usr/local/src/moonfire/moonfire-nvr $ find . -type f -name "*.rs" |xargs grep --context=5 -n Flush
        ./src/mp4.rs-1410-
        ./src/mp4.rs-1411-    fn append_u64(&mut self, v: u64) {
        ./src/mp4.rs-1412-        self.buf.write_u64::<BigEndian>(v).expect("Vec write shouldn't fail");
        ./src/mp4.rs-1413-    }
        ./src/mp4.rs-1414-
        ./src/mp4.rs:1415:    /// Flushes the buffer: appends a slice for everything written into the buffer so far,
        ./src/mp4.rs-1416-    /// noting the position which has been flushed. Call this method prior to adding any non-buffer
        ./src/mp4.rs-1417-    /// slice.
        ./src/mp4.rs-1418-    fn flush_buf(&mut self) -> Result<(), Error> {
        ./src/mp4.rs-1419-        let len = self.buf.len();
        ./src/mp4.rs-1420-        if self.unflushed_buf_pos < len {
        --
        ./db/db.rs-1036-                   log.gced.iter().join(", ")).unwrap();
        ./db/db.rs-1037-        }
        ./db/db.rs-1038-        if log_msg.is_empty() {
        ./db/db.rs-1039-            log_msg.push_str(" no recording changes");
        ./db/db.rs-1040-        }
        ./db/db.rs:1041:        info!("Flush {} (why: {}):{}", self.flush_count, reason, &log_msg);
        ./db/db.rs-1042-        for cb in &self.on_flush {
        ./db/db.rs-1043-            cb();
        ./db/db.rs-1044-        }
        ./db/db.rs-1045-        Ok(())
        ./db/db.rs-1046-    }
        --
        ./db/db.rs-2021-    ///      synced.
        ./db/db.rs-2022-    ///    * moves old recordings to the garbage table as requested by `delete_oldest_recordings`.
        ./db/db.rs-2023-    ///    * removes entries from the garbage table as requested by `mark_sample_files_deleted`.
        ./db/db.rs-2024-    ///
        ./db/db.rs-2025-    /// On success, for each affected sample file directory with a flush watcher set, sends a
        ./db/db.rs:2026:    /// `Flush` event.
        ./db/db.rs-2027-    pub(crate) fn flush(&mut self, reason: &str) -> Result<(), Error> {
        ./db/db.rs-2028-        self.db.flush(self.clocks, reason)
        ./db/db.rs-2029-    }
        ./db/db.rs-2030-}
        ./db/db.rs-2031-
        --
        ./db/signal.rs-514-        for &t in &to_delete {
        ./db/signal.rs-515-            self.points_by_time.remove(&t).expect("point exists");
        ./db/signal.rs-516-        }
        ./db/signal.rs-517-    }
        ./db/signal.rs-518-
        ./db/signal.rs:519:    /// Flushes all pending database changes to the given transaction.
        ./db/signal.rs-520-    ///
        ./db/signal.rs-521-    /// The caller is expected to call `post_flush` afterward if the transaction is
        ./db/signal.rs-522-    /// successfully committed. No mutations should happen between these calls.
        ./db/signal.rs-523-    pub fn flush(&mut self, tx: &Transaction) -> Result<(), Error> {
        ./db/signal.rs-524-        let mut i_stmt = tx.prepare(r#"
        --
        ./db/auth.rs-665-            s.revocation_reason = Some(reason as i32);
        ./db/auth.rs-666-        }
        ./db/auth.rs-667-        Ok(())
        ./db/auth.rs-668-    }
        ./db/auth.rs-669-
        ./db/auth.rs:670:    /// Flushes all pending database changes to the given transaction.
        ./db/auth.rs-671-    ///
        ./db/auth.rs-672-    /// The caller is expected to call `post_flush` afterward if the transaction is
        ./db/auth.rs-673-    /// successfully committed.
        ./db/auth.rs-674-    pub fn flush(&self, tx: &Transaction) -> Result<(), Error> {
        ./db/auth.rs-675-        let mut u_stmt = tx.prepare(r#"
        --
        ./db/writer.rs-85-}
        ./db/writer.rs-86-
        ./db/writer.rs-87-/// A command sent to the syncer. These correspond to methods in the `SyncerChannel` struct.
        ./db/writer.rs-88-enum SyncerCommand<F> {
        ./db/writer.rs-89-    AsyncSaveRecording(CompositeId, recording::Duration, F),
        ./db/writer.rs:90:    DatabaseFlushed,
        ./db/writer.rs:91:    Flush(mpsc::SyncSender<()>),
        ./db/writer.rs-92-}
        ./db/writer.rs-93-
        ./db/writer.rs-94-/// A channel which can be used to send commands to the syncer.
        ./db/writer.rs-95-/// Can be cloned to allow multiple threads to send commands.
        ./db/writer.rs-96-pub struct SyncerChannel<F>(mpsc::Sender<SyncerCommand<F>>);
        --
        ./db/writer.rs-102-/// State of the worker thread.
        ./db/writer.rs-103-struct Syncer<C: Clocks + Clone, D: DirWriter> {
        ./db/writer.rs-104-    dir_id: i32,
        ./db/writer.rs-105-    dir: D,
        ./db/writer.rs-106-    db: Arc<db::Database<C>>,
        ./db/writer.rs:107:    planned_flushes: std::collections::BinaryHeap<PlannedFlush>,
        ./db/writer.rs-108-}
        ./db/writer.rs-109-
        ./db/writer.rs:110:struct PlannedFlush {
        ./db/writer.rs-111-    /// Monotonic time at which this flush should happen.
        ./db/writer.rs-112-    when: Timespec,
        ./db/writer.rs-113-
        ./db/writer.rs-114-    /// Recording which prompts this flush. If this recording is already flushed at the planned
        ./db/writer.rs-115-    /// time, it can be skipped.
        --
        ./db/writer.rs-121-    /// Senders to drop when this time is reached. This is for test instrumentation; see
        ./db/writer.rs-122-    /// `SyncerChannel::flush`.
        ./db/writer.rs-123-    senders: Vec<mpsc::SyncSender<()>>,
        ./db/writer.rs-124-}
        ./db/writer.rs-125-
        ./db/writer.rs:126:// PlannedFlush is meant for placement in a max-heap which should return the soonest flush. This
        ./db/writer.rs:127:// PlannedFlush is greater than other if its when is _less_ than the other's.
        ./db/writer.rs:128:impl Ord for PlannedFlush {
        ./db/writer.rs-129-    fn cmp(&self, other: &Self) -> Ordering {
        ./db/writer.rs-130-        other.when.cmp(&self.when)
        ./db/writer.rs-131-    }
        ./db/writer.rs-132-}
        ./db/writer.rs-133-
        ./db/writer.rs:134:impl PartialOrd for PlannedFlush {
        ./db/writer.rs-135-    fn partial_cmp(&self, other: &Self) -> Option<Ordering> {
        ./db/writer.rs-136-        Some(self.cmp(other))
        ./db/writer.rs-137-    }
        ./db/writer.rs-138-}
        ./db/writer.rs-139-
        ./db/writer.rs:140:impl PartialEq for PlannedFlush {
        ./db/writer.rs-141-    fn eq(&self, other: &Self) -> bool {
        ./db/writer.rs-142-        self.when == other.when
        ./db/writer.rs-143-    }
        ./db/writer.rs-144-}
        ./db/writer.rs-145-
        ./db/writer.rs:146:impl Eq for PlannedFlush {}
        ./db/writer.rs-147-
        ./db/writer.rs-148-/// Starts a syncer for the given sample file directory.
        ./db/writer.rs-149-///
        ./db/writer.rs-150-/// The lock must not be held on `db` when this is called.
        ./db/writer.rs-151-///
        --
        ./db/writer.rs-169-    let (mut syncer, path) = Syncer::new(&db.lock(), db2, dir_id)?;
        ./db/writer.rs-170-    syncer.initial_rotation()?;
        ./db/writer.rs-171-    let (snd, rcv) = mpsc::channel();
        ./db/writer.rs-172-    db.lock().on_flush(Box::new({
        ./db/writer.rs-173-        let snd = snd.clone();
        ./db/writer.rs:174:        move || if let Err(e) = snd.send(SyncerCommand::DatabaseFlushed) {
        ./db/writer.rs-175-            warn!("Unable to notify syncer for dir {} of flush: {}", dir_id, e);
        ./db/writer.rs-176-        }
        ./db/writer.rs-177-    }));
        ./db/writer.rs-178-    Ok((SyncerChannel(snd),
        ./db/writer.rs-179-        thread::Builder::new()
        --
        ./db/writer.rs-248-    /// For testing: flushes the syncer, waiting for all currently-queued commands to complete,
        ./db/writer.rs-249-    /// including the next scheduled database flush (if any). Note this doesn't wait for any
        ./db/writer.rs-250-    /// post-database flush garbage collection.
        ./db/writer.rs-251-    pub fn flush(&self) {
        ./db/writer.rs-252-        let (snd, rcv) = mpsc::sync_channel(0);
        ./db/writer.rs:253:        self.0.send(SyncerCommand::Flush(snd)).unwrap();
        ./db/writer.rs-254-        rcv.recv().unwrap_err();  // syncer should just drop the channel, closing it.
        ./db/writer.rs-255-    }
        ./db/writer.rs-256-}
        ./db/writer.rs-257-
        ./db/writer.rs-258-/// Lists files which should be "abandoned" (deleted without ever recording in the database)
        --
        ./db/writer.rs-400-        };
        ./db/writer.rs-401-
        ./db/writer.rs-402-        // Have a command; handle it.
        ./db/writer.rs-403-        match cmd {
        ./db/writer.rs-404-            SyncerCommand::AsyncSaveRecording(id, dur, f) => self.save(id, dur, f),
        ./db/writer.rs:405:            SyncerCommand::DatabaseFlushed => self.collect_garbage(),
        ./db/writer.rs:406:            SyncerCommand::Flush(flush) => {
        ./db/writer.rs-407-                // The sender is waiting for the supplied writer to be dropped. If there's no
        ./db/writer.rs-408-                // timeout, do so immediately; otherwise wait for that timeout then drop it.
        ./db/writer.rs-409-                if let Some(mut f) = self.planned_flushes.peek_mut() {
        ./db/writer.rs-410-                    f.senders.push(flush);
        ./db/writer.rs-411-                }
        --
        ./db/writer.rs-467-        let now = self.db.clocks().monotonic();
        ./db/writer.rs-468-        let when = now + how_soon;
        ./db/writer.rs-469-        let reason = format!("{} sec after start of {} {}-{} recording {}",
        ./db/writer.rs-470-                             s.flush_if_sec, duration, c.short_name, s.type_.as_str(), id);
        ./db/writer.rs-471-        trace!("scheduling flush in {} because {}", how_soon, &reason);
        ./db/writer.rs:472:        self.planned_flushes.push(PlannedFlush {
        ./db/writer.rs-473-            when,
        ./db/writer.rs-474-            reason,
        ./db/writer.rs-475-            recording: id,
        ./db/writer.rs-476-            senders: Vec::new(),
        ./db/writer.rs-477-        });
        ./db/writer.rs-478-    }
        ./db/writer.rs-479-
        ./db/writer.rs:480:    /// Flushes the database if necessary to honor `flush_if_sec` for some recording.
        ./db/writer.rs-481-    /// Called from worker thread when one of the `planned_flushes` arrives.
        ./db/writer.rs-482-    fn flush(&mut self) {
        ./db/writer.rs:483:        trace!("Flushing");
        ./db/writer.rs-484-        let mut l = self.db.lock();
        ./db/writer.rs-485-
        ./db/writer.rs-486-        // Look through the planned flushes and see if any are still relevant. It's possible
        ./db/writer.rs-487-        // they're not because something else (e.g., a syncer for a different sample file dir)
        ./db/writer.rs-488-        // has flushed the database in the meantime.
        --
        ./db/writer.rs-968-            planned_flushes: std::collections::BinaryHeap::new(),
        ./db/writer.rs-969-        };
        ./db/writer.rs-970-        let (syncer_snd, syncer_rcv) = mpsc::channel();
        ./db/writer.rs-971-        tdb.db.lock().on_flush(Box::new({
        ./db/writer.rs-972-            let snd = syncer_snd.clone();
        ./db/writer.rs:973:            move || if let Err(e) = snd.send(super::SyncerCommand::DatabaseFlushed) {
        ./db/writer.rs-974-                warn!("Unable to notify syncer for dir {} of flush: {}", dir_id, e);
        ./db/writer.rs-975-            }
        ./db/writer.rs-976-        }));
        ./db/writer.rs-977-        Harness {
        ./db/writer.rs-978-            dir_id,
        --
        ./db/writer.rs-1014-        w.close(Some(1)).unwrap();
        ./db/writer.rs-1015-        assert!(h.syncer.iter(&h.syncer_rcv)); // AsyncSave
        ./db/writer.rs-1016-        assert_eq!(h.syncer.planned_flushes.len(), 1);
        ./db/writer.rs-1017-        assert!(h.syncer.iter(&h.syncer_rcv)); // planned flush
        ./db/writer.rs-1018-        assert_eq!(h.syncer.planned_flushes.len(), 0);
        ./db/writer.rs:1019:        assert!(h.syncer.iter(&h.syncer_rcv)); // DatabaseFlushed
        ./db/writer.rs-1020-        f.ensure_done();
        ./db/writer.rs-1021-        h.dir.ensure_done();
        ./db/writer.rs-1022-
        ./db/writer.rs-1023-        // Then a 1-byte recording.
        ./db/writer.rs-1024-        let f = MockFile::new();
        --
        ./db/writer.rs-1047-        assert!(h.syncer.iter(&h.syncer_rcv)); // AsyncSave
        ./db/writer.rs-1048-        assert_eq!(h.syncer.planned_flushes.len(), 1);
        ./db/writer.rs-1049-        trace!("expecting planned flush");
        ./db/writer.rs-1050-        assert!(h.syncer.iter(&h.syncer_rcv)); // planned flush
        ./db/writer.rs-1051-        assert_eq!(h.syncer.planned_flushes.len(), 0);
        ./db/writer.rs:1052:        trace!("expecting DatabaseFlushed");
        ./db/writer.rs:1053:        assert!(h.syncer.iter(&h.syncer_rcv)); // DatabaseFlushed
        ./db/writer.rs:1054:        trace!("expecting DatabaseFlushed again");
        ./db/writer.rs:1055:        assert!(h.syncer.iter(&h.syncer_rcv)); // DatabaseFlushed again
        ./db/writer.rs-1056-        f.ensure_done();
        ./db/writer.rs-1057-        h.dir.ensure_done();
        ./db/writer.rs-1058-
        ./db/writer.rs-1059-        // Garbage should be marked collected on the next database flush.
        ./db/writer.rs-1060-        {
        --
        ./db/writer.rs-1067-            assert!(dir.garbage_needs_unlink.is_empty());
        ./db/writer.rs-1068-            assert!(dir.garbage_unlinked.is_empty());
        ./db/writer.rs-1069-        }
        ./db/writer.rs-1070-
        ./db/writer.rs-1071-        assert_eq!(h.syncer.planned_flushes.len(), 0);
        ./db/writer.rs:1072:        assert!(h.syncer.iter(&h.syncer_rcv)); // DatabaseFlushed
        ./db/writer.rs-1073-
        ./db/writer.rs-1074-        // The syncer should shut down cleanly.
        ./db/writer.rs-1075-        drop(h.channel);
        ./db/writer.rs-1076-        h.db.lock().clear_on_flush();
        ./db/writer.rs-1077-        assert_eq!(h.syncer_rcv.try_recv().err(),
        --
        ./db/writer.rs-1115-        drop(w);
        ./db/writer.rs-1116-        assert!(h.syncer.iter(&h.syncer_rcv)); // AsyncSave
        ./db/writer.rs-1117-        assert_eq!(h.syncer.planned_flushes.len(), 1);
        ./db/writer.rs-1118-        assert!(h.syncer.iter(&h.syncer_rcv)); // planned flush
        ./db/writer.rs-1119-        assert_eq!(h.syncer.planned_flushes.len(), 0);
        ./db/writer.rs:1120:        assert!(h.syncer.iter(&h.syncer_rcv)); // DatabaseFlushed
        ./db/writer.rs-1121-        f.ensure_done();
        ./db/writer.rs-1122-        h.dir.ensure_done();
        ./db/writer.rs-1123-
        ./db/writer.rs-1124-        {
        ./db/writer.rs-1125-            let l = h.db.lock();
        --
        ./db/writer.rs-1162-
        ./db/writer.rs-1163-        assert!(h.syncer.iter(&h.syncer_rcv)); // AsyncSave
        ./db/writer.rs-1164-        assert_eq!(h.syncer.planned_flushes.len(), 1);
        ./db/writer.rs-1165-        assert!(h.syncer.iter(&h.syncer_rcv)); // planned flush
        ./db/writer.rs-1166-        assert_eq!(h.syncer.planned_flushes.len(), 0);
        ./db/writer.rs:1167:        assert!(h.syncer.iter(&h.syncer_rcv)); // DatabaseFlushed
        ./db/writer.rs-1168-        f.ensure_done();
        ./db/writer.rs-1169-        h.dir.ensure_done();
        ./db/writer.rs-1170-
        ./db/writer.rs-1171-        // Then a 1-byte recording.
        ./db/writer.rs-1172-        let f = MockFile::new();
        --
        ./db/writer.rs-1201-
        ./db/writer.rs-1202-        assert!(h.syncer.iter(&h.syncer_rcv)); // AsyncSave
        ./db/writer.rs-1203-        assert_eq!(h.syncer.planned_flushes.len(), 1);
        ./db/writer.rs-1204-        assert!(h.syncer.iter(&h.syncer_rcv)); // planned flush
        ./db/writer.rs-1205-        assert_eq!(h.syncer.planned_flushes.len(), 0);
        ./db/writer.rs:1206:        assert!(h.syncer.iter(&h.syncer_rcv)); // DatabaseFlushed
        ./db/writer.rs-1207-        f.ensure_done();
        ./db/writer.rs-1208-        h.dir.ensure_done();
        ./db/writer.rs-1209-
        ./db/writer.rs-1210-        // Garbage should be marked collected on the next flush.
        ./db/writer.rs-1211-        {
        --
        ./db/writer.rs-1217-            let dir = l.sample_file_dirs_by_id().get(&h.dir_id).unwrap();
        ./db/writer.rs-1218-            assert!(dir.garbage_needs_unlink.is_empty());
        ./db/writer.rs-1219-            assert!(dir.garbage_unlinked.is_empty());
        ./db/writer.rs-1220-        }
        ./db/writer.rs-1221-
        ./db/writer.rs:1222:        assert!(h.syncer.iter(&h.syncer_rcv)); // DatabaseFlushed
        ./db/writer.rs-1223-
        ./db/writer.rs-1224-        // The syncer should shut down cleanly.
        ./db/writer.rs-1225-        drop(h.channel);
        ./db/writer.rs-1226-        h.db.lock().clear_on_flush();
        ./db/writer.rs-1227-        assert_eq!(h.syncer_rcv.try_recv().err(),
        --
        ./db/writer.rs-1252-        drop(w);
        ./db/writer.rs-1253-
        ./db/writer.rs-1254-        assert!(h.syncer.iter(&h.syncer_rcv)); // AsyncSave
        ./db/writer.rs-1255-        assert_eq!(h.syncer.planned_flushes.len(), 1);
        ./db/writer.rs-1256-
        ./db/writer.rs:1257:        // Flush and let 30 seconds go by.
        ./db/writer.rs-1258-        h.db.lock().flush("forced").unwrap();
        ./db/writer.rs:1259:        assert!(h.syncer.iter(&h.syncer_rcv)); // DatabaseFlushed
        ./db/writer.rs-1260-        assert_eq!(h.syncer.planned_flushes.len(), 1);
        ./db/writer.rs-1261-        h.db.clocks().sleep(time::Duration::seconds(30));
        ./db/writer.rs-1262-
        ./db/writer.rs-1263-        // Then, a 1-byte recording.
        ./db/writer.rs-1264-        let mut w = Writer::new(&h.dir, &h.db, &h.channel, testutil::TEST_STREAM_ID,
        --
        ./db/writer.rs-1285-        assert_eq!(h.syncer.planned_flushes.len(), 1);
        ./db/writer.rs-1286-        assert!(h.syncer.iter(&h.syncer_rcv)); // planned flush
        ./db/writer.rs-1287-        assert_eq!(h.db.clocks().monotonic(), time::Timespec::new(91, 0));
        ./db/writer.rs-1288-        assert_eq!(h.db.lock().flushes(), db_flush_count_before + 1);
        ./db/writer.rs-1289-        assert_eq!(h.syncer.planned_flushes.len(), 0);
        ./db/writer.rs:1290:        assert!(h.syncer.iter(&h.syncer_rcv)); // DatabaseFlushed
        ./db/writer.rs-1291-
        ./db/writer.rs-1292-        f1.ensure_done();
        ./db/writer.rs-1293-        f2.ensure_done();
        ./db/writer.rs-1294-        h.dir.ensure_done();
        ./db/writer.rs-1295-
        jlpoole@ares /usr/local/src/moonfire/moonfire-nvr $