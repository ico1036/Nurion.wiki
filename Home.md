### Nurion Wiki ( test )  
1. 샘플위치 
 - hdf5샘플 위치 (by 호경): /xrootd_user/hknam/xrootd2/sample4Nurion/2018DAS/Delphes/presel  
 - delphes 샘플 위치 (by 호경) 
   - noPU: /xrootd_user/hknam/xrootd2/sample4Nurion/2018DAS/Delphes/Jet_correction
   - PU: /xrootd_user/hknam/xrootd2/sample4Nurion/2018DAS/Delphes/Jetcorrec_32PU
2. 샘플 전처리 방법  
 - 전처리 코드 디렉토리: https://github.com/ico1036/Nurion/tree/master/N01_Prepare_Sample/root2hdf5
 - 전처리 코드:  ( delphes root 파일 -> hdf5 파일 with baseline selection cut )
   - 링크: [prepare_data_knu4.py](https://github.com/ico1036/Nurion/blob/master/N01_Prepare_Sample/root2hdf5/prepare_data_knu4.py)
 - 전처리 input 데이터 ( root file )  
   - 링크: [https://github.com/ico1036/Nurion/blob/master/N01_Prepare_Sample/root2hdf5/test_delphes.list](test_delphes.list)  
 - 실행방법  
```bash
source run_prepare_data.sh
```  