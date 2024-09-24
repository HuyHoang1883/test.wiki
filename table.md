yysystem.proto

syntax = "proto3";

package yysystem;

option cc_enable_arenas = true;
option java_multiple_files = true;


service YYSpeech {
    rpc RecognizeStream(stream StreamRequest) returns (stream StreamResponse) {};
    rpc Recognize(Request) returns (Response) {};
    rpc Morphologize(MorphologizeRequest) returns (MorphologizeResponse) {};
}

| 説明 | 詳細 |
| --- | --- |
| 双方向ストリーミング音声認識	|  |
| 単項音声認識 | 未実装 |
| 形態素解析 | 未実装 |

