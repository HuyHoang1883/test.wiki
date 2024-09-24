
  | 説明 | 詳細
-- | -- | --
service YYSpeech { |   |  
rpc RecognizeStream(stream StreamRequest) returns (stream StreamResponse) {}; | 双方向ストリーミング音声認識 |  
rpc Recognize(Request) returns (Response) {}; | 単項音声認識 | 未実装
rpc Morphologize(MorphologizeRequest) returns (MorphologizeResponse) {}; | 形態素解析 | 未実装
} |   |  


