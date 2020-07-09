# Methods involved in Account  

1. The method used to get the household list - Server  
  
        public Integer calDailyWage(Integer hourlyWage, String startTime, String endTime) {
            dailyWage = 0;
    
            if(hourlyWage == null) {
                hourlyWage = 8590;
            }
    
            String formatStartTime = startTime.substring(11, 13);   // 09
            String formatEndTime = endTime.substring(11, 13);   // 12
            Integer workStartTime = Integer.parseInt(formatStartTime);   // 9
            Integer workEndTime = Integer.parseInt(formatEndTime);   // 12
    
            List<Boolean> timeList = new ArrayList<>(Arrays.asList(new Boolean[24]));  // index 0~23
            Collections.fill(timeList, Boolean.FALSE);
    
            if(workStartTime < workEndTime) {   // 근무 시간이 하루 안에 시작 및 종료
                for(int i=workStartTime; i<workEndTime; i++) {
                    timeList.set(i, Boolean.TRUE);
                }
            } else {   // 근무 시간이 자정을 넘어감
                for(int i=workStartTime; i<=23; i++) {
                    timeList.set(i, Boolean.TRUE);
                }
                for(int i=0; i<workEndTime; i++) {
                    timeList.set(i, Boolean.TRUE);
                }
            }
    
            Map<Integer, Integer> timeMap = new HashMap<>();
            for(int i=0; i<=23; i++) {
                if(timeList.get(i) == Boolean.TRUE) {
                    if(i>=6 && i<=21) {
                        timeMap.put(i, hourlyWage);   // 주간 기본 시급
                    } else {
                        timeMap.put(i, (int)(hourlyWage*1.5));   // 야간 수당
                    }
                }
            }
    
            dailyWage = timeMap.values().stream().reduce(0, Integer::sum);
            return dailyWage;
        }


2. Using Ajax - Client  
  
        mounted() {
          const _date = new Date();
          const _curYear = _date.getFullYear();
          const _curMonth = _date.getMonth() + 1;
    
          // 처음에 현재 년/월에 맞는 데이터가 들어오도록
          this.selectedDate = {
            year: `${_curYear}`,
            month: `${_curMonth < 10 ? '0':''}${_curMonth}`,
          };
    
          this.getAccountsByDate();
        },
        methods: {
          selectYear(selectedItem) {
            this.selectedYear = selectedItem;
            this.selectedDate.year = this.selectedYear;
          },
          selectMonth(selectedItem) {
            this.total = 0;   // 검색 전 월까지 선택했을 때 누적 지출액 0으로
            this.selectedMonth = selectedItem;
            this.selectedDate.month = this.selectedMonth;
          },
          getAccountsByDate() {
            const requestData = {
              year: this.selectedDate.year,
              month: this.selectedDate.month
            };
    
            // Ajax를 이용해 필요한 데이터만을 요청
            ApiSvc.post("/monthly", requestData)
              .then(res => {
                this.accounts = res.data;
                // initialize total value.
                this.total = res.data
                  .map(obj => obj.price)
                  .reduce((price1, price2) => price1 + price2, 0)
                  .toString().replace(/\B(?=(\d{3})+(?!\d))/g, ",");
              })
              .catch(e => console.log(e));
          },
