### psql -U postgres synofoto -c "SELECT * from unit where filename = '2023-06-09 22.29.17.mov'"
```bash
root@Dollar_DS723:~# psql -U postgres synofoto -c "SELECT * from unit where filename = '2023-06-09 22.29.17.mov'"
  id   | id_user | type | item_type |        filename         | filesize |  createtime   |   mtime    | takentime  |          duplicate_hash          | cache_key  |          resolution          | index_st
age | version | id_geocoding | id_item | mobile_cache_mtime | reindex_flag |   normalized_filename   | is_major | id_folder |                             name_for_sort                             | index_
version 
-------+---------+------+-----------+-------------------------+----------+---------------+------------+------------+----------------------------------+------------+------------------------------+---------
----+---------+--------------+---------+--------------------+--------------+-------------------------+----------+-----------+-----------------------------------------------------------------------+-------
--------
 79713 |       0 |    1 |         1 | 2023-06-09 22.29.17.mov | 10277527 | 1688762514420 | 1688733713 | 1686349757 | DCF6B8DFBBB6F4A410492108668CFB8D | 1688733717 | {"height":1080,"width":1920}+|         
 71 |  369851 |              |   79713 |         1688733714 |            0 | 2023-06-09 22.29.17.MOV | t        |       872 | 0000002023-0000000006-0000000009 0000000022.0000000029.0000000017.MOV |       
      2
       |         |      |           |                         |          |               |            |            |                                  |            |                              |         
    |         |              |         |                    |              |                         |          |           |                                                                       | 
 79211 |       0 |    1 |         1 | 2023-06-09 22.29.17.mov | 10277527 | 1687037433214 | 1686320957 | 1686349757 | DCF6B8DFBBB6F4A410492108668CFB8D | 1688366781 | {"height":0,"width":0}      +|         
 71 |  369757 |              |   79211 |         1687008633 |            0 | 2023-06-09 22.29.17.MOV | t        |       864 | 0000002023-0000000006-0000000009 0000000022.0000000029.0000000017.MOV |       
      2
       |         |      |           |                         |          |               |            |            |                                  |            |                              |         
    |         |              |         |                    |              |                         |          |           |                                                                       | 
(2 rows)

```
### psql -U postgres synofoto -c "SELECT * from folder where id in (SELECT id_folder from unit where filename = '2023-06-09 22.29.17.mov')"
```bash
root@Dollar_DS723:~# psql -U postgres synofoto -c "SELECT * from folder where id in (SELECT id_folder from unit where filename = '2023-06-09 22.29.17.mov')"
 id  | id_user |                        name                         | parent | name_for_sort | permission | mtime | passphrase_share | shared | sort_by | sort_direction | permission_parent | name_for_sea
rch 
-----+---------+-----------------------------------------------------+--------+---------------+------------+-------+------------------+--------+---------+----------------+-------------------+-------------
----
 864 |       0 | /芋and囧 戀愛ing/2023/0609-0612 芋圓去馬來西亞/0609 |    863 | 0000000609    |            |     0 |                  | f      |       0 |              0 |                48 | 0609
 872 |       0 | /芋and囧 戀愛ing/2023/0609-0612 芋圓去馬來西亞/test |    863 | TEST          |            |     0 |                  | f      |       0 |              0 |                48 | TEST
(2 rows)
```
### psql -U postgres synofoto -c "SELECT * from thumbnail where id_unit in (SELECT id from unit where filename = '2023-06-09 22.29.17.mov')"
```bash
root@Dollar_DS723:~# psql -U postgres synofoto -c "SELECT * from thumbnail where id_unit in (SELECT id from unit where filename = '2023-06-09 22.29.17.mov')"
 type | status | id_unit 
------+--------+---------
    3 |      1 |   79713
    0 |      1 |   79713
    1 |      1 |   79713
    2 |      2 |   79713
    3 |      1 |   79211
    0 |      1 |   79211
    1 |      1 |   79211
    2 |      2 |   79211
(8 rows)
```
### psql -U postgres synofoto -c "SELECT * from video_convert where id_unit in (SELECT id from unit where filename = '2023-06-09 22.29.17.mov')"
```
root@Dollar_DS723:~# psql -U postgres synofoto -c "SELECT * from video_convert where id_unit in (SELECT id from unit where filename = '2023-06-09 22.29.17.mov')"
 duration | quality | video_info | audio_info | id_unit 
----------+---------+------------+------------+---------
(0 rows)
```

### psql -U postgres synofoto -c "SELECT * from video_additional where id_unit in (SELECT id from unit where filename = '2023-06-09 22.29.17.mov')"
```
root@Dollar_DS723:~# psql -U postgres synofoto -c "SELECT * from video_additional where id_unit in (SELECT id from unit where filename = '2023-06-09 22.29.17.mov')"
 duration |                                                                                                               video_info                                                                        
                                       |                                  audio_info                                   | id_unit 
----------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
---------------------------------------+-------------------------------------------------------------------------------+---------
     7000 | {"container_type":"mp4","frame_bitrate":11520814,"frame_rate_den":1001,"frame_rate_num":30000,"orientation":8,"resolution_x":1920,"resolution_y":1080,"video_bitrate":11281680,"video_codec":"he
vc","video_level":0,"video_profile":0}+| {"audio_bitrate":189670,"audio_codec":"aac_lc","channel":2,"frequency":44100}+|   79713
          |                                                                                                                                                                                                 
                                       |                                                                               | 
        0 | {"container_type":"","frame_bitrate":0,"frame_rate_den":0,"frame_rate_num":0,"orientation":8,"resolution_x":0,"resolution_y":0,"video_bitrate":0,"video_codec":"","video_level":0,"video_profile
":0}                                  +| {"audio_bitrate":0,"audio_codec":"","channel":0,"frequency":0}               +|   79211
          |                                                                                                                                                                                                 
                                       |                                                                               | 
(2 rows)
```