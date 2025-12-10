ARG BUILD_FROM
FROM $BUILD_FROM

# Create Working Directory
WORKDIR /app

# Copy local projects
COPY HA_enoceanmqtt /app/HA_enoceanmqtt

# Install enoceanmqtt and requirements
COPY requirements.txt .
RUN apk add --no-cache python3 py3-pip git && \
    python3 -m venv /app/venv && \
    . /app/venv/bin/activate && \
    python3 -m pip install --upgrade pip && \
    pip3 install -r requirements.txt && \
    pip3 install git+https://github.com/ChristopheHD/enocean.git  && \
    git clone -b master --single-branch --depth 1 https://github.com/embyt/enocean-mqtt.git && \
    cd enocean-mqtt && pip install -e . && cd .. && \
    cp -rf /app/HA_enoceanmqtt/enoceanmqtt/. /app/enocean-mqtt/enoceanmqtt/

# Copy data for add-on
COPY run.sh .
RUN chmod a+x run.sh

CMD [ "/app/run.sh" ]
