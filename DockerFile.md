#DockerFile

FROM ascdc/jdk8 -- 기본 이미지 지정\
ADD test.jar app.jar -- 현재 위치의 test.jar 파일을 app.jar라는 이름으로 이미지에 적재\
ENV JAVA_OPTS=""\
ENTRYPOINT \["java"," -jar"," /app.jar"\] -- 이미지가 컨테이너화 되며 실행될 명령을 입력