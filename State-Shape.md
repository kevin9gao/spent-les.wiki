``` javascript

store = {
    session: {},
    plans: {
        planId: {
            planData,
            tips:{
                tipId: {
                        tipData
                    }
            },
            images: {normalizedImageData}
        },
        optionalOrderedList: []
    }
    directMessages: {
        recipientId: {
            chatLogs,
            user: {userData of recipient}
        }
    }
}

```