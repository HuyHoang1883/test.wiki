<html xmlns:v="urn:schemas-microsoft-com:vml" xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:x="urn:schemas-microsoft-com:office:excel" xmlns="http://www.w3.org/TR/REC-html40">
<head>

<meta name=Generator content="Microsoft Excel">
<!--[if !mso]>
<style>
v\:* {behavior:url(#default#VML);}
o\:* {behavior:url(#default#VML);}
x\:* {behavior:url(#default#VML);}
.shape {behavior:url(#default#VML);}
</style>
<![endif]-->
<style>
<!--.font0
	{color:#000000;
	font-size:11.0pt;
	font-family:游ゴシック;
	font-weight:400;
	font-style:normal;
	text-decoration:none;}
.font1
	{color:#000000;
	font-size:24.0pt;
	font-family:游ゴシック;
	font-weight:400;
	font-style:normal;
	text-decoration:none;}
.font2
	{color:#000000;
	font-size:16.0pt;
	font-family:游ゴシック;
	font-weight:400;
	font-style:normal;
	text-decoration:none;}
.font3
	{color:#999999;
	font-size:16.0pt;
	font-family:游ゴシック;
	font-weight:400;
	font-style:normal;
	text-decoration:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-left:1px;
	padding-right:1px;
	mso-ignore:padding;
	color:#000000;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:游ゴシック;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-number-format:General;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	text-align:general;
	vertical-align:bottom;
	white-space:nowrap;
	mso-rotate:0;
	mso-protection:locked visible;}
.et1
	{mso-generic-font-family:auto;
	mso-font-charset:134;
	vertical-align:middle;}
.et2
	{color:#000000;
	font-size:24.0pt;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	vertical-align:middle;}
.et3
	{color:#000000;
	font-size:16.0pt;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	vertical-align:middle;}
.et4
	{color:#000000;
	font-size:16.0pt;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	vertical-align:middle;
	white-space:normal;}
.et5
	{color:#000000;
	font-size:16.0pt;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	border:.5pt solid #000000;
	background:#B2DFDB;
	mso-pattern:#B2DFDB none;
	vertical-align:middle;}
.et6
	{color:#000000;
	font-size:16.0pt;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	border:.5pt solid #000000;
	background:#B2DFDB;
	mso-pattern:#B2DFDB none;
	vertical-align:middle;
	white-space:normal;}
.et7
	{color:#000000;
	font-size:16.0pt;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	border:.5pt solid #000000;
	vertical-align:middle;}
.et8
	{color:#000000;
	font-size:16.0pt;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	border:.5pt solid #000000;
	vertical-align:middle;
	white-space:normal;}
.et9
	{color:#999999;
	font-size:16.0pt;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	vertical-align:middle;}
.et10
	{color:#999999;
	font-size:16.0pt;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	border:.5pt solid #000000;
	vertical-align:middle;}
.et11
	{color:#999999;
	font-size:16.0pt;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	border:.5pt solid #000000;
	vertical-align:middle;
	white-space:normal;}
-->
</style>
</head>
<body>
<!--StartFragment-->

yysystem.proto |   |   |  
-- | -- | -- | --
  |   |   |  
  |   |   |  
  | syntax = "proto3"; |   |  
  |   |   |  
  | package yysystem; |   |  
  |   |   |  
  | option cc_enable_arenas = true; |   |  
  | option java_multiple_files = true; |   |  
  |   |   |  
  |   | 説明 | 詳細
  | service YYSpeech { |   |  
  | rpc RecognizeStream(stream StreamRequest) returns (stream StreamResponse) {}; | 双方向ストリーミング音声認識 |  
  | rpc Recognize(Request) returns (Response) {}; | 単項音声認識 | 未実装
  | rpc Morphologize(MorphologizeRequest) returns (MorphologizeResponse) {}; | 形態素解析 | 未実装
  | } |   |  
  |   |   |  
  |   | 説明 | 詳細
  | message Status { |   | 参考
  | int32 code = 1; | エラーコード | 参考(https://grpc.github.io/grpc/core/md_doc_statuscodes.html)
  | string message = 2; | エラーメッセージ |  
  | string details = 3; | エラーの詳細 |  
  | } |   |  


<!--EndFragment-->
</body>

</html>
