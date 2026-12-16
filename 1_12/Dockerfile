FROM ubuntu

EXPOSE 5001

WORKDIR /usr/src/app

COPY . .

RUN apt update && apt install -y curl

RUN curl -sL https://deb.nodesource.com/setup_16.x | bash

RUN apt install -y nodejs && npm i

RUN npm run build && npm install -g serve

CMD ["serve", "-s", "-l", "5001", "build"]
