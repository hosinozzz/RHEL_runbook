特定期間のファイル検索・一括削除手順 (find)
 誤削除防止・データクリーンアップ専用ガイド [A5最適化]
오래된 로그나 아카이브 파일이 누적되어 디렉터리를 압축할 때, 특정 날짜 범위(예: 2026년 상반
기)를 지정하여 검색하고 안전하게 삭제하는 실무 커맨드입니다.
1. 특정 기간 지정 파일 검색 (2026.01.01 ~ 2026.06.30)
임시 타임스탬프 파일을 생성하여, 해당 범위 내에 수정된(mtime) 파일만 핀포인트로 식별합니다.
① 검색용 기준 파일 생성 (시작일시 및 종료일시 정의):
※ touch -t YYYYMMDDhhmm 서식을 사용합니다. 종료일은 6월 30일 23시 59분으로 설정
합니다.
touch -t 202601010000 /tmp/start_date
touch -t 202606302359 /tmp/end_date
② 지정한 기간 내의 파일만 검색 및 리스트 출력:
find /var/log/app -type f -newer /tmp/start_date ! -newer /tmp/
end_date -exec ls -lh {} +
➔ 주의: 삭제를 감행하기 전에 반드시 이 커맨드로 대상 파일 목록을 눈으로 더블 체크해야 합니
다.
2. 기간 지정 검색 결과만 안전하게 삭제하기
검색된 대상을 자동으로 삭제하는 커맨드입니다. 삭제 작업은 되돌릴 수 없으므로 극도의 주의가 필
요합니다.
 鉄則：いきなり rm を実行しないこと
경로 지정 오류나 아스타 성격의 오작동을 막기 위해, -delete 옵션이나 rm 을 붙이기 전 상단의
1번 리스트 출력 커맨드로 대상을 확인하는 과정이 선행되어야 합니다.
방법 A: find 자체 내장 옵션으로 삭제 (권장・고속 처리)
검색된 파일들을 별도의 프로세스 호출 없이 내부적으로 즉시 삭제하므로 대량 파일 처리에 효율
적입니다.
find /var/log/app -type f -newer /tmp/start_date ! -newer /tmp/
end_date -delete
방법 B: xargs + rm 조합으로 삭제 (삭제 대상 로그 기록 시 유용)
무엇이 지워지는지 로그를 실시간으로 보거나 남기면서 작업할 때 유용합니다.
•
•
•
•
RHEL Runbook | find - Date Range & Deletion 1
find /var/log/app -type f -newer /tmp/start_date ! -newer /tmp/
end_date | xargs rm -f
③ 작업 완료 후 임시 파일 청소:
rm /tmp/start_date /tmp/end_date