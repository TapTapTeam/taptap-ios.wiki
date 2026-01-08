- SearchFeature
```mermaid
flowchart TD
    Start([Action 발생]) --> CheckAction{Action 타입}
    
    CheckAction -->|onAppear| InitFocus[topAppBar.setSearchFieldFocus true]
    InitFocus --> LoadRecent1[recentSearch.onAppear]
    LoadRecent1 --> LoadRecent2[recentLink.onAppear]
    LoadRecent2 --> End1([초기화 완료])
    
    CheckAction -->|backgroundTapped| RemoveFocus[topAppBar.setSearchFieldFocus false]
    RemoveFocus --> End2([포커스 해제 완료])
    
    CheckAction -->|topAppBar.delegate| CheckDelegate1{Delegate 타입}
    
    CheckDelegate1 -->|searchTriggered query| SetSubmitted1[isSearchSubmitted = true]
    SetSubmitted1 --> AddRecentSearch[recentSearch.add query]
    AddRecentSearch --> LoadResult[searchResult.loadSearchResult query]
    LoadResult --> End3([검색 실행 완료])
    
    CheckDelegate1 -->|searchQueryChanged query| SetNotSubmitted[isSearchSubmitted = false]
    SetNotSubmitted --> UpdateSuggestionText[searchSuggestion.searchText = query]
    UpdateSuggestionText --> LoadSuggestion[searchSuggestion.loadSuggestionItem query]
    LoadSuggestion --> Debounce[Debounce 0.5초<br/>cancelInFlight]
    Debounce --> End4([자동완성 로딩])
    
    CheckDelegate1 -->|backButtonTapped| PopNav[linkNavigator.pop]
    PopNav --> End5([뒤로가기 완료])
    
    CheckAction -->|recentSearch.delegate| CheckDelegate2{Delegate 타입}
    
    CheckDelegate2 -->|chipTapped term| SetSubmitted2[isSearchSubmitted = true]
    SetSubmitted2 --> RemoveFocus2[topAppBar.setSearchFieldFocus false]
    RemoveFocus2 --> SetSearchText[topAppBar.setSearchText term]
    SetSearchText --> LoadResult2[searchResult.loadSearchResult term]
    LoadResult2 --> End6([최근 검색어로 검색])
    
    CheckAction -->|topAppBar<br/>recentSearch<br/>recentLink<br/>searchResult<br/>searchSuggestion| NoOp[자식 Feature에서 처리<br/>return .none]
    NoOp --> End7([자식에게 위임])
```

- SearchResultFeature
```mermaid
flowchart TD
    Start([Action 발생]) --> CheckAction{Action 타입}
    
    CheckAction -->|loadSearchResult| SaveQuery[State.query = query]
    SaveQuery --> RunEffect[Effect 실행:<br/>swiftDataClient.searchLinks]
    RunEffect --> SendResponse[searchResponse 액션 발송]
    SendResponse --> End1([Effect 완료])
    
    CheckAction -->|searchResponse| UpdateResult[State.searchResult = items]
    UpdateResult --> UpdateFiltered[State.filteredSearchResult = items]
    UpdateFiltered --> ResetCategory[State.selectedCategoryTitle = '카테고리']
    ResetCategory --> End2([State 업데이트 완료])
    
    CheckAction -->|linkCardTapped| Navigate[linkNavigator.push<br/>.linkDetail, item]
    Navigate --> End3([네비게이션 완료])
    
    CheckAction -->|categoryButtonTapped| ExtractCategories[searchResult에서<br/>카테고리 추출]
    ExtractCategories --> RemoveDuplicates[중복 제거 및 정렬]
    RemoveDuplicates --> MapToProps[CategoryProps로 변환]
    MapToProps --> AddAll[전체 카테고리 추가]
    AddAll --> CreateBottomSheet[selectBottomSheet<br/>State 생성]
    CreateBottomSheet --> End4([바텀시트 표시])
    
    CheckAction -->|selectBottomSheet<br/>.categorySelected| CheckCategory{category 값}
    CheckCategory -->|전체| SetAllTitle[selectedCategoryTitle<br/>= '카테고리']
    SetAllTitle --> ShowAll[filteredSearchResult<br/>= searchResult]
    ShowAll --> End5([전체 결과 표시])
    
    CheckCategory -->|특정 카테고리| SetTitle[selectedCategoryTitle<br/>= category]
    SetTitle --> FilterResults[filteredSearchResult<br/>필터링 적용]
    FilterResults --> End6([필터링된 결과 표시])
    
    CheckAction -->|selectBottomSheet<br/>기타| NoOp[상태 변경 없음]
    NoOp --> End7([처리 완료])
```

- RecentSearchFeature
```mermaid
flowchart TD
    Start([Action 발생]) --> CheckAction{Action 타입}
    
    CheckAction -->|onAppear| RunLoad[Effect 실행:<br/>recentSearchClient.load]
    RunLoad --> SendLoad[loadRecentSearches 액션 발송]
    SendLoad --> End1([Effect 완료])
    
    CheckAction -->|loadRecentSearches| MapTerms[검색어 배열을<br/>SearchTerm 객체로 변환]
    MapTerms --> GenerateIDs[각 항목에 UUID 생성]
    GenerateIDs --> UpdateSearches[State.searches<br/>= IdentifiedArray]
    UpdateSearches --> End2([State 업데이트 완료])
    
    CheckAction -->|add| RunAdd[Effect 실행:<br/>recentSearchClient.add term]
    RunAdd --> SendLoadAfterAdd[loadRecentSearches 액션 발송<br/>업데이트된 목록]
    SendLoadAfterAdd --> End3([Effect 완료])
    
    CheckAction -->|del| FindItem{searches에서<br/>id로 검색}
    FindItem -->|항목 없음| NoOp1[return .none]
    NoOp1 --> End4([처리 종료])
    FindItem -->|항목 있음| RunRemove[Effect 실행:<br/>recentSearchClient.remove text]
    RunRemove --> SendLoadAfterDel[loadRecentSearches 액션 발송<br/>업데이트된 목록]
    SendLoadAfterDel --> End5([Effect 완료])
    
    CheckAction -->|clear| RunClear[Effect 실행:<br/>recentSearchClient.clear]
    RunClear --> SendLoadAfterClear[loadRecentSearches 액션 발송<br/>업데이트된 목록]
    SendLoadAfterClear --> End6([Effect 완료])
    
    CheckAction -->|chipTapped| SendDelegate[delegate 액션 발송<br/>.chipTapped term]
    SendDelegate --> End7([Delegate로 전달])
    
    CheckAction -->|delegate| NoOp2[상태 변경 없음<br/>부모 Feature에서 처리]
    NoOp2 --> End8([처리 완료])
    
```

- RecentLinkFeature
```mermaid
flowchart TD
    Start([Action 발생]) --> CheckAction{Action 타입}
    
    CheckAction -->|onAppear| RunFetch[Effect 실행:<br/>swiftDataClient.fetchRecentLinks]
    RunFetch --> SendResponse[recentLinkResponse 액션 발송]
    SendResponse --> End1([Effect 완료])
    
    CheckAction -->|recentLinkResponse| UpdateState[State.recentLinkItem<br/>= items]
    UpdateState --> End2([State 업데이트 완료])
    
    CheckAction -->|recentLinkTapped| Navigate[linkNavigator.push<br/>.linkDetail, item]
    Navigate --> End3([네비게이션 완료])
```

- SearchSuggestionFeature
```mermaid
flowchart TD
    Start([Action 발생]) --> CheckAction{Action 타입}
    
    CheckAction -->|loadSuggestionItem| CheckQuery{query가<br/>비어있는가?}
    CheckQuery -->|Yes 비어있음| ClearSuggestion[State.suggestionItem<br/>= 빈 배열]
    ClearSuggestion --> End1([처리 완료])
    
    CheckQuery -->|No 값 있음| RunSearch[Effect 실행:<br/>swiftDataClient.searchLinks query]
    RunSearch --> SendResponse[suggestionResponse 액션 발송]
    SendResponse --> End2([Effect 완료])
    
    CheckAction -->|suggestionResponse| UpdateSuggestion[State.suggestionItem<br/>= items]
    UpdateSuggestion --> End3([State 업데이트 완료])
    
    CheckAction -->|suggestionTapped| Navigate[linkNavigator.push<br/>.linkDetail, item]
    Navigate --> End4([네비게이션 완료])
```