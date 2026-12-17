FROM golang:1.27 AS build 
WORKDIR /src 
COPY go.mod ./ 
COPY *.go ./ 
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /out/app . 

  
# distroless ไม่มี Tools อื่นนอกจาก Tools สสำหรับไว้ Run App เท่านั้นป้องกัน Hacker เจาะเข้าทาง Image 
FROM gcr.io/distroless/static-debian12:nonroot 
COPY --from=build /out/app /app 
# User nonroot เท่านั้น เพื่อโดน Hack แล้วก็ไม่สามารถเข้าถึงอะไรได้เลย
USER nonroot:nonroot
EXPOSE 8080 
ENTRYPOINT ["/app"] 

# ใน Image ควรจะมีแค่ OS + runtime ที่เอาไว้ Run Application เท่านั้น 