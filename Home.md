## Nurion Wiki ( test )  

### Issue
- Delphes 샘플을 만드는 과정은 아직 다시 할 필요가 없지만, hdf5파일을 만드는 과정은 일하다가 여러번 반복할 수 있음, 그리고 새로운 코드로 변경예정  
- 샘플 개수에 문제가 있음. Gen 샘플 몇개인지 Selected sample 몇개인지 조사하고 통일할 필요가 있음  

### 1. 샘플위치( GSDC KISTI UI server )
 - hdf5샘플 위치 (by 호경): /xrootd_user/hknam/xrootd2/sample4Nurion/2018DAS/Delphes/presel  
 - delphes 샘플 위치 (by 호경) 
   - noPU: /xrootd_user/hknam/xrootd2/sample4Nurion/2018DAS/Delphes/Jet_correction
   - PU: /xrootd_user/hknam/xrootd2/sample4Nurion/2018DAS/Delphes/Jetcorrec_32PU  
### 2. 샘플 전처리  
Delphes output 파일 즉 root 파일을 hdf5 포멧 파일로 바꾸고, baseline selection 적용, 이미지화 하는 과정  
즉 위의 1 번에서 hdf5 위치에 나온 파일을 만드는 과정입니다    
 - Issue: 위의 delphes 샘플을 만드는 과정은 아직 다시 할 필요가 없지만,hdf5파일을 만드는 과정은 일하다가 여러번 반복할 수 있음, 그리고 새로운 코드로 변경예정   
 - 전처리 코드 디렉토리: https://github.com/ico1036/Nurion/tree/master/N01_Prepare_Sample/root2hdf5
 - 전처리 코드:  ( delphes root 파일 -> hdf5 파일 with baseline selection cut )
   - 링크: [prepare_data_knu4.py](https://github.com/ico1036/Nurion/blob/master/N01_Prepare_Sample/root2hdf5/prepare_data_knu4.py)
 - 전처리 input 데이터 ( root file )  
   - 링크: [test_delphes.list](https://github.com/ico1036/Nurion/blob/master/N01_Prepare_Sample/root2hdf5/test_delphes.list)  
 - 실행방법  
```bash
source run_prepare_data.sh
```  