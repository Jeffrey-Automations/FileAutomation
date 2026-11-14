# 測試覆蓋度：FileAutomation

測量日期：2026-10-28。數字來自這台 Windows 機器上的一次實測，不是估計，也不是只數檔案。

| 項目 | 內容 |
|---|---|
| 直譯器 | 3.14.4 |
| 直譯器說明 | 專案 .venv |
| 工具 | coverage 7.15.0，`coverage run --branch` |
| 測量範圍 | `automation_file` |
| 測試路徑 | `tests` |
| 命令 | `python -m coverage run --branch --source=automation_file -m pytest tests` |
| 敘述覆蓋 | 88.71%（20280 / 22862） |
| 分支覆蓋 | 82.23%（3888 / 4728） |
| 測試結果 | 3 failed, 4277 passed, 134 skipped in 108.22s (0:01:48)（pytest 結束碼 1） |
| 耗時 | 122.7 秒 |

敘述覆蓋是執行到的敘述數除以全部敘述數。分支覆蓋是執行到的分支數除以全部分支數。兩者分開算，沒有把分支混進敘述百分比。

## 覆蓋較低的檔案

只列這次測量裡敘述覆蓋最低的檔案，最多 12 個。

| 檔案 | 敘述覆蓋 | 已覆蓋 / 敘述 |
|---|---:|---:|
| `automation_file/remote/google_drive/download_ops.py` | 13.95% | 6 / 43 |
| `automation_file/remote/google_drive/search_ops.py` | 14.63% | 6 / 41 |
| `automation_file/remote/s3/download_ops.py` | 16.67% | 7 / 42 |
| `automation_file/remote/s3/upload_ops.py` | 22.73% | 10 / 44 |
| `automation_file/remote/google_drive/upload_ops.py` | 23.53% | 12 / 51 |
| `automation_file/remote/dropbox_api/list_ops.py` | 23.53% | 4 / 17 |
| `automation_file/remote/fsspec_bridge.py` | 23.86% | 21 / 88 |
| `automation_file/remote/s3/list_ops.py` | 25.0% | 4 / 16 |
| `automation_file/storage/fsspec_storage.py` | 25.59% | 54 / 211 |
| `automation_file/remote/azure_blob/list_ops.py` | 26.67% | 4 / 15 |
| `automation_file/remote/sftp/upload_ops.py` | 27.03% | 10 / 37 |
| `automation_file/storage/sftp_storage.py` | 27.85% | 44 / 158 |

## 重掃（2026-10-28）

同一套覆蓋度命令再跑一次。覆蓋度與上次同一量級。下面是這次仍然失敗的測試。

- FAILED tests/test_deprecation.py::test_a_message_is_logged_once_per_process
- FAILED tests/test_storage_gdrive.py::test_an_upload_is_resumable_and_typed_by_the_target_name
- FAILED tests/test_storage_onedrive.py::test_a_small_file_goes_up_in_one_request
