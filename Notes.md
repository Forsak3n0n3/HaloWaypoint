# Reverse-engineering notes (decrypted default.xex, image base 0x82000000, addr = 0x82000000 + file_off - 0x3000)

Code that references the key strings (found by lis/addi scan; not yet disassembled):
- 0x8279b93c  HashRequired config read
- 0x8279cddc  "GetCareer" request builder
- 0x8279ceb0 / 0x827bbd68  "GetFriendCareer"
- 0x8279dd3c  SignatureRequired config read (XmlManager)
- 0x827a48c4  "/@decompress" (asset XML attribute; assets can be .lzx compressed)
- 0x827b352c  "registerclientv2.txt" (TMS download)
- 0x827d3bfc  "x-signature" response header handling (HttpRequest.cpp)

Facts from strings/RTTI:
- Responses are consumed as XML (TinyXPath, /root/data/friends, xml.zip, <h4_*_config.xml> UI configs).
- Requests: POST bin/xtsw, HTTP/1.1, gzip accepted; response headers x-signature, x-signature-expiry.
- Auric calls are addressed as auric://Microsoft.Games.Auric.WebService.Career, AuricService/GetCareer etc.
- Halo 4 service record data: c_webservice_h4_service_record (summary, campaign, spartan ops, war games, medals, bests).
- Not decoded: the xtsw envelope, and how x-signature is computed/verified.
