Copy ./pru/mappings/original-ledscape.json to your new mapping file

edit it, swapping the values for the desired output pin

check it by running `node pru/pinmap.js --mapping pru/mappings/potty-ledscape3.json`

run `pru/build_all_templates.sh`

`make clean`

`make -B`

wait a minute

edit /etc/ledscape.service to point to the new mapping file
restart ledscape.service `systemctl restart ledscape.service`
