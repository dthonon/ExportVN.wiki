Tracing http headers
$ tshark tcp port 80 -2 -R "http.response || http.request" -O http
