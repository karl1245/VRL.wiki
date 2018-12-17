## Info
### Jõudlustesti tegime leheküljel Loadimpact. Testi pikkuseks on 10 min ja maksimaalne kasutajate hulk sellel ajahetkel on 30 kasutajat. 

## Kiirused:
         Minimaalne:7 ms
         Maksimaalne: 252 ms
         Keskmine: 33 ms

[Jõudlustest 1](https://imgur.com/a/rHUP81g)
[Jõudlustest 2](https://imgur.com/a/4baE5Ml)

Jõudlustesti script: 

import { group, sleep } from 'k6';
import http from 'k6/http';

// Version: 1.3
// Creator: Load Impact URL test analyzer

export let options = {
    stages: [
        {
            "duration": "2m0s",
            "target": 30
        },
        {
            "duration": "6m0s",
            "target": 30
        },
        {
            "duration": "2m0s",
            "target": 0
        }
    ],
    maxRedirects: 0,
    discardResponseBodies: true,
};

export default function() {

	group("page_1 - https://obscure-beach-22779.herokuapp.com/", function() {
		let req, res;
		req = [{
			"method": "get",
			"url": "https://obscure-beach-22779.herokuapp.com/",
			"params": {
				"headers": {
					"Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,image/apng,*/*;q=0.8",
					"Connection": "keep-alive",
					"Accept-Encoding": "gzip, deflate",
					"Host": "obscure-beach-22779.herokuapp.com",
					"Accept-Language": "en-US",
					"Upgrade-Insecure-Requests": "1",
					"User-Agent": "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) HeadlessChrome/62.0.3183.0 Safari/537.36"
				}
			}
		},{
			"method": "get",
			"url": "https://obscure-beach-22779.herokuapp.com/static/css/1.2c10ef71.chunk.css",
			"params": {
				"headers": {
					"Accept": "text/css,*/*;q=0.1",
					"Connection": "keep-alive",
					"Accept-Encoding": "gzip, deflate",
					"Referer": "https://obscure-beach-22779.herokuapp.com/",
					"Host": "obscure-beach-22779.herokuapp.com",
					"Accept-Language": "en-US",
					"User-Agent": "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) HeadlessChrome/62.0.3183.0 Safari/537.36"
				}
			}
		},{
			"method": "get",
			"url": "https://obscure-beach-22779.herokuapp.com/static/css/main.2c2b8cfc.chunk.css",
			"params": {
				"headers": {
					"Accept": "text/css,*/*;q=0.1",
					"Connection": "keep-alive",
					"Accept-Encoding": "gzip, deflate",
					"Referer": "https://obscure-beach-22779.herokuapp.com/",
					"Host": "obscure-beach-22779.herokuapp.com",
					"Accept-Language": "en-US",
					"User-Agent": "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) HeadlessChrome/62.0.3183.0 Safari/537.36"
				}
			}
		},{
			"method": "get",
			"url": "https://obscure-beach-22779.herokuapp.com/static/js/1.a837ae9b.chunk.js",
			"params": {
				"headers": {
					"Accept": "*/*",
					"Connection": "keep-alive",
					"Accept-Encoding": "gzip, deflate",
					"Referer": "https://obscure-beach-22779.herokuapp.com/",
					"Host": "obscure-beach-22779.herokuapp.com",
					"Accept-Language": "en-US",
					"User-Agent": "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) HeadlessChrome/62.0.3183.0 Safari/537.36"
				}
			}
		},{
			"method": "get",
			"url": "https://obscure-beach-22779.herokuapp.com/static/js/main.d1d4c3ed.chunk.js",
			"params": {
				"headers": {
					"Accept": "*/*",
					"Connection": "keep-alive",
					"Accept-Encoding": "gzip, deflate",
					"Referer": "https://obscure-beach-22779.herokuapp.com/",
					"Host": "obscure-beach-22779.herokuapp.com",
					"Accept-Language": "en-US",
					"User-Agent": "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) HeadlessChrome/62.0.3183.0 Safari/537.36"
				}
			}
		}];
		res = http.batch(req);
		// Random sleep between 5s and 10s
		sleep(Math.floor(Math.random()*5+5));
	});

}


