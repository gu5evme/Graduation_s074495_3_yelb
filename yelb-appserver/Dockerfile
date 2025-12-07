FROM ruby:2.7-slim
LABEL maintainer="massimo@it20.info"

################## BEGIN INSTALLATION ######################

# Set the working directory to /app
WORKDIR /app

COPY yelb-appserver.rb yelb-appserver.rb
COPY Gemfile Gemfile
COPY modules modules

ENV LANG=en_us.UTF-8
ENV LC_ALL=C.UTF-8
ENV RACK_ENV=production

RUN apt-get update
RUN apt-get install libpq-dev build-essential postgresql-client -y

RUN gem install sinatra rackup --no-document
RUN gem install puma -v 6.6.1 --no-document
RUN gem install redis --no-document
RUN gem install pg -v 1.2.0 --no-document

### this installs the AWS SDK for DynamoDB (so that appserver can talk to DDB Vs the default Postgres/Redis)
RUN gem install aws-sdk-dynamodb --no-document

# Set the working directory to /
WORKDIR /
ADD startup.sh startup.sh

##################### INSTALLATION END #####################

CMD ["./startup.sh"]
