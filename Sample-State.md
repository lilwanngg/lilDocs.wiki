`{`
  `entities: {`
    `users: {`
      `1: {`
        `id: 1,`
        `email: "user1@email.com",`
        `authoredDocIds: [11],`
        `authoredCommentIds: [1]`
      `},`
      `2: {`
        `id: 2,`
        `email: "user2@email.com",`
        `authoredDocIds: [25],`
        `authoredCommentIds: [],`
      `},`
      `3: {`
        `id: 3,`
        `email: "user3@email.com",`
        `authoredDocIds: [12],`
        `authoredCommentIds: [2, 4],`
      `}`
    `},`
    `documents: {`
      `11: {`
        `id: 11,`
        `title: "Untitled",`
        `content: "the rest is still unwritten",`
        `userId: 1,`
        `commentsIds: [1, 2, 4]`
      `},`
      `12: {`
        `id: 12,`
        `title: "Hello world",`
        `content: "wheeeee",`
        `userId: 2,`
        `commentsIds: []`
      `},`
      `25: {`
        `id: 25,`
        `title: "doc3",`
        `content: "an essay or a book or something",`
        `userId: 3,`
        `commentsIds: []`
      `}`
    `},`
    `comments: {`
      `1: {`
        `id: 1,`
        `comment: "this comment belongs to doc2",`
        `docId: 11`
        `userId: 1,`
        `startIndex: 0,`
        `endIndex: 10,`
        `parentComment: nil`
      `},`
      `2: {`
        `id: 2,`
        `comment: "this comment is attached to comment1",`
        `docId: 11`
        `userId: 3,`
        `startIndex: 0,`
        `endIndex: 10,`
        `parentComment: 1`
      `},`
      `4: {`
        `id: 4,`
        `comment: "this comment also belongs to doc2",`
        `docId: 11`
        `userId: 3,`
        `startIndex: 14,`
        `endIndex: 20,`
        `parentComment: nil`
      `}`
    `},`
    `editPermissions: {`
      `1: {`
        `userId: 1,`
        `docId: 11,`
      `},`
      `2: {`
        `userId: 3,`
        `docId: 11,`
      `},`
      `3: {`
        `userId: 3,`
        `docId: 25,`
      `},`
      `4: {`
        `userId: 2,`
        `docId: 12,`
      `},`
    `}`
    `viewPermissions: {`
      `1: {`
        `userId: 3,`
        `docId: 12,`
      `},`
      `2: {`
        `userId: 2,`
        `docId: 25,`
      `},`
    `}`
  `},`
  `errors: {`
    `login: ["Incorrect username/password combination"],`
    `editPermission: ["You do not have permission to edit this document"]`
  `},`
  `session: { currentUserId: 1 }`
`}`